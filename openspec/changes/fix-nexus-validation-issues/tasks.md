# Tasks

## 1. Internal Link `@target` Propagation (`NXV606`)

- [x] 1.1 Update `NXobject.finalize()` in `src/secop_to_nexus/nxs_base_classes/NXobject.py` to run a post-wiring pass on the root that stamps `@target` with the canonical HDF5 path on every group or dataset targeted by a child `NXreference` (excluding attribute-kind references such as `default`); verify `uv run pytest tests/test_core_model.py` passes.
- [x] 1.2 Add unit tests in `tests/test_core_model.py` covering `@target` stamping for group links, dataset links (both dataclass fields and `extra_fields`), repeated links to the same target, unreferenced objects, and attribute-only references, and verify `uv run pytest tests/test_core_model.py` passes.

## 2. `NX_INT8` Dtype and Typed Parameter Logs (`NXV401` on `NXlog` & `NXsensor`)

- [x] 2.1 Add `NX_INT8` (`nx_dtype = "NX_INT8"`) to `src/secop_to_nexus/nxs_base_classes/NXdtypes.py` (included in `NX_NUMBER`) and add a unit test in `tests/test_core_model.py` verifying its serialized `@dtype` token; verify `uv run pytest tests/test_core_model.py` passes.
- [x] 2.2 Update `src/secop_to_nexus/mapping.py` so changing boolean columns stored in `NXlog` are converted to `NX_INT8` (`0`/`1`), changing JSON-encoded columns (`@secop_encoding == "json"`) are stored as `<param>_log` `NXcollection` groups (holding `time`, `value`, and optional `description`), and constant non-float `value` parameters on `NXsensor` stay in `value_log` without generating a constant-value `NXdata` plot. Verify `uv run pytest tests/test_mapping.py` passes after updating affected expectations.
- [x] 2.3 Add/update tests in `tests/test_mapping.py` for changing boolean logs (`int8` dtype in `NXlog`), constant boolean fields (still `NX_BOOLEAN`), changing JSON logs (`NXcollection` with `time` and `value`), constant integer/enum `NXsensor` `value` staying in `value_log` without a plot, and constant float `NXsensor` `value` still collapsing to `value`, and update `README.md` to document these behaviors; verify `uv run pytest tests/test_mapping.py` passes.

## 3. `secop_description` Container & Non-Deprecated `NXsample` Links (`NXV401` on `NXnote` & `NXV303`)

- [x] 3.1 Update `src/secop_to_nexus/mapping.py` to store `/entry/instrument/secop_description` as an `NXcollection` (keeping `type`, `description`, and UTF-8 `data` datasets) instead of `NXnote`, and update `tests/test_mapping.py` and `README.md`; verify `uv run pytest tests/test_mapping.py` passes.
- [x] 3.2 Update `_build_sample()` and `main_modules` default-plot resolution in `src/secop_to_nexus/mapping.py` so sample `temperature` with a changing log links `/entry/sample/temperature` to `value_log/value`, sample `magnetic_field` with a changing log links `/entry/sample/magnetic_field` to `value_log`, other quantities keep `<quantity>_log`, and `@default` still selects the main plotted sample module; update `tests/test_mapping.py` (including a `magnetic_field` sample case) and `README.md`, and verify `uv run pytest tests/test_mapping.py` passes.

## 4. End-to-End Validation

- [x] 4.1 Run the full test suite (`uv run pytest`) and drift check (`uv run python tools/generate_nx_classes.py --check`) and confirm all checks pass.
- [x] 4.2 Regenerate test fixture `.nxs` files and run `nexusvalidator` across them, confirming 0 errors and 0 `NXV606`, `NXV401`, and `NXV303` warnings.
