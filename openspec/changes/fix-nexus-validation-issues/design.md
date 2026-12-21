# Design

## Context

See [proposal.md](./proposal.md) for motivation and scope. `secop-to-nexus` constructs an in-memory `NXobject` dataclass tree (`build_nexus_tree()`), calls `root.finalize()` to wire parent/name pointers so `NXreference` instances can resolve absolute HDF5 paths, and serializes the tree to NexusCreator's dict format (`to_nexus_dict()`) which `NexusHDF5Writer` writes to HDF5.

`NexusHDF5Writer` writes `{"@link": path}` as an `h5py.SoftLink(path)` and maps `@dtype` tokens including `NX_INT8`, `NX_INT64`, `NX_FLOAT64`, `NX_BOOLEAN`, and `NX_CHAR`.

## Goals / Non-Goals

**Goals:**
- Eliminate all `NXV606`, `NXV401`, and `NXV303` warnings reported by `nexusvalidator` across test fixtures and `secant` exports.
- Keep `secop_description` and changing JSON-encoded logs human-readable in HDF5 viewers (h5web, NeXpy).
- Keep the `NXobject` / `NexusHDF5Writer` architecture intact without adding new runtime dependencies or modifying generated base-class files (`tools/generate_nx_classes.py`).

**Non-Goals:**
- Changing `NexusHDF5Writer` to emit HDF5 hard links instead of soft links (stamping `@target` on link targets satisfies both `nexusvalidator` and NeXus link readers without needing upstream changes in `nexuscreator`).
- Changing `secop-to-nexus` from single-`NXentry` to multi-`NXentry` on configuration parameter changes (deferred to a separate design exploring `_signal_format` and config-change segmentation).
- Eliminating expected `NXV301` warnings for arbitrary SECoP parameters and `@secop_*` attributes.

## Decisions

### 1. Stamp `@target` during `NXobject.finalize()`

- **Decision:** Add a second pass at the end of `NXobject.finalize()` (only when called on the root, i.e., `self.parent is None`, after all `parent`/`_name` links are wired) that walks the tree for child `NXreference` values (in dataclass fields, `extra_fields`, `extra_groups`, and dict fields — excluding attribute-kind fields like `default`), resolves each target's canonical path, and stamps `target`:
  - If `ref.field is None`: set `ref.target.extra_attrs["target"] = ref.resolve()`.
  - If `ref.field is not None`: locate the `NXdtype` dataset on `ref.target` (either via dataclass field matching `nx_name`/field name or via `ref.target.extra_fields[ref.field]`) and set `dataset.attrs["target"] = ref.resolve()`.
- **Why over stamping in `mapping.py`:** Doing it in `NXobject.finalize()` works automatically for every link (including hand-constructed trees like `test_end_to_end.py` and future callers) and guarantees `@target` is present before `to_nexus_dict()` runs regardless of traversal order.
- **Alternative considered:** Stamping inside `to_nexus_dict()`. Rejected because a link can be visited after its target group/dataset has already been serialized to a dict, missing `@target` unless `to_nexus_dict()` runs two passes or mutates the output dict by path.

### 2. Add `NX_INT8` in `NXdtypes.py` and convert changing boolean logs

- **Decision:** Add an `NX_INT8` dataclass (`nx_dtype = "NX_INT8"`) to `src/secop_to_nexus/nxs_base_classes/NXdtypes.py` and include it in the `NX_NUMBER` type alias. When `mapping.py` places an `NX_BOOLEAN` column into an `NXlog` (either because it changed or because a constant boolean `value` on `NXsensor` stays in `value_log`), convert the column to `NX_INT8(np.asarray(col.value, dtype=np.int8), units=col.units, attrs=dict(col.attrs), array=True)`. Constant boolean fields written directly on a group remain `NX_BOOLEAN`.
- **Why over `NX_INT` (`int64`):** `int8` uses 1 byte per sample instead of 8, matches standard HDF5 boolean-as-integer practice, is natively supported by `NexusHDF5Writer` (`'nx_int8': np.int8`), and satisfies `NXlog/value: NX_NUMBER`.
- **Alternative considered:** Converting all booleans (including constant fields) to `int8`. Rejected because constant fields are not constrained by `NXlog/value: NX_NUMBER`, and native `NX_BOOLEAN` is clearer for scalar flags like `_heater_on`.

### 3. Store changing JSON-encoded logs in `NXcollection`

- **Decision:** Introduce a helper in `mapping.py` that builds an `NXcollection` (instead of `NXlog`) when a log's value column is JSON-encoded (`"secop_encoding" in col.attrs`, i.e., `NX_CHAR` with `secop_encoding == "json"`). Place `time`, `value`, and optional `description` in `collection.extra_fields`, keeping the `<param>_log` group name.
- **Why:** `NXobject.nxdl.xml` permits unnamed `NXcollection` children on every base class, and `NXcollection` sets `ignoreExtraFields="true"` / `ignoreExtraAttributes="true"`. Verified against `nexusvalidator` that `<module>/<param>_log` with `NX_class == "NXcollection"` produces zero warnings and does not conflict with `NXobject`'s `GROUPNAME_log` partial pattern.
- **Alternative considered:** Dropping changing JSON logs (like changing strings). Rejected because structured/ragged values (such as mass-spec `_mass` and `_mid_descriptor`) carry real experimental data that should not be silently discarded.

### 4. Guard `NXsensor/value` constant-field collapse and suppress plots for constant `value_log`

- **Decision:** In `mapping.py`, when deciding whether a constant parameter `name` collapses to a plain field on `group`:
  - Treat `"value"` as non-collapsible on `NXsensor` whenever `not isinstance(nxlog.value, NX_FLOAT)`.
  - For a constant `value` that remains in `value_log`, convert `NX_BOOLEAN` to `NX_INT8` (or JSON to `NXcollection`) using the same log-packaging helper as changing logs.
  - In `_plot(module, value_log)`, return `None` if `value_log` is not an `NXlog` (e.g., `NXcollection`), not `(NX_FLOAT, NX_INT)` (including `NX_INT8`), or if `_constant(value_log.value)` is `True` (so constant non-float `NXsensor` values that stay in `value_log` still produce no plot, matching existing behavior for constant values).
- **Why:** Preserves exact integer/enum dtypes without casting to `float64` (which would lose integer semantics for enums and indices) while eliminating all 40 `NXV401` warnings on `NXsensor:103`.

### 5. Non-deprecated `NXsample` quantity links & default plot selection

- **Decision:** In `_build_sample()`:
  - When `best.log is not None`:
    - If `quantity == "temperature"`: `sample.extra_fields["temperature"] = NXreference(best.log, "value")` (linking the `NX_FLOAT` dataset, matching `NXsample/temperature`).
    - Else if `quantity == "magnetic_field"` and `isinstance(best.log, NXlog)`: `sample.extra_groups["magnetic_field"] = NXreference(best.log)` (matching `NXsample/magnetic_field: NXlog`).
    - Else: `sample.extra_groups[f"{quantity}_log"] = NXreference(best.log)` (unchanged for all other quantities).
  - Return or track the selected `best` module names (or inspect both `sample.extra_groups.values()` and `sample.extra_fields.values()` for `ref.target is link.log`) so `main_modules` continues to select `T_sample` for `@default`.
- **Why:** Matches NIAC `v2026.01` `NXsample.nxdl.xml` directly (where `temperature` is an `NX_FLOAT` field, `magnetic_field` is an `NXlog` group, and `temperature_log` / `magnetic_field_log` are both deprecated).

### 6. Change `/entry/instrument/secop_description` from `NXnote` to `NXcollection`

- **Decision:** Build `secop_description` as an `NXcollection` with `extra_fields` `type = NX_CHAR("application/json")`, `description = NX_CHAR("SECoP describe message of the SEC node")`, and `data = NX_CHAR(json.dumps(node))`.
- **Why:** In real `secant` exports, `secop_description` reaches ~411 KB (`sim_hotel`), exceeding HDF5's 64 KB attribute limit, so it must stay a dataset. `NXnote/data` requires `NX_BINARY` (`uint8`), which renders as a byte array rather than JSON text in viewers. Using `NXcollection` keeps the exact same HDF5 path and readable UTF-8 dataset layout while producing zero `NXV401`/`NXV301` warnings.

## Risks / Trade-offs

- **[Breaking change for consumers checking `secop_description@NX_class == "NXnote"` or `/entry/sample/temperature_log`]** → Document clearly in `README.md` and release notes; paths under `secop_description/data` remain identical, and `/entry/sample/temperature` is the standard NIAC replacement for `temperature_log`.
- **[Single-value constant integer `NXsensor` now exposes `value_log/value` instead of `value`]** → Consumers reading `NXsensor` already need to handle both `value` and `value_log` because changing sensors only have `value_log`; keeping non-float values in `value_log` aligns with `NXsensor`'s `NX_FLOAT` schema.
- **[`NXobject.finalize()` mutates target `attrs` / `extra_attrs` to add `@target`]** → Only sets `"target"` to the deterministic canonical path (`ref.resolve()`), so calling `finalize()` multiple times is idempotent.
