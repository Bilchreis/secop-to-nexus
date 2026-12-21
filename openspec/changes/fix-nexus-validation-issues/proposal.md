# Proposal

## Why

Validating files produced by `secop-to-nexus` (both test fixtures and live `secant` exports) with HZB's `nexusvalidator` (`NIAC v2026.01` + `HZB 2026.11` profile) surfaces repeatable NeXus base-class compliance warnings: internal soft links missing `@target` (`NXV606`), non-numeric `NXlog/value` datasets (`NXV401` on `NXlog:79`), integer constant values written to float-typed `NXsensor/value` (`NXV401` on `NXsensor:103`), string JSON written to `NX_BINARY`-typed `NXnote/data` (`NXV401` on `NXnote:76`), and the deprecated `NXsample/temperature_log` group (`NXV303`). Fixing these issues brings generated files into clean compliance with NeXus base-class types, links, and deprecations without sacrificing viewer readability or recorded data.

## What Changes

- **Stamp `@target` on internal link targets (`NXV606`)**: During tree finalization/serialization, automatically attach `@target` (the canonical HDF5 path of the original object) to every group or dataset referenced by an `NXreference`, so soft links are recognized as valid NeXus links.
- **Store changing boolean logs as `int8` (`0`/`1`) in `NXlog` (`NXV401` on `NXlog:79`)**: Convert changing boolean SECoP parameters to signed 8-bit integers (`NX_INT8`) when stored in an `NXlog` (satisfying `NX_NUMBER`), while keeping constant boolean fields as `NX_BOOLEAN` and preserving `@secop_datainfo`.
- **Store changing JSON-encoded logs in `NXcollection` instead of `NXlog` (`NXV401` on `NXlog:79`)**: Write changing structured/ragged parameters that fall back to JSON strings (`@secop_encoding = "json"`) as `<param>_log` groups with `NX_class = "NXcollection"` (holding `time`, `value`, and optional `description`) instead of `NXlog`.
- **Keep non-float constant `NXsensor` `value` parameters in `value_log` (`NXV401` on `NXsensor:103`)**: Only collapse a constant `value` parameter onto `NXsensor/value` when its column type is `NX_FLOAT`; keep constant `NX_INT` (and non-float) `value` parameters on `NXsensor` inside `value_log` (without generating a single-point `NXdata` plot).
- **Replace deprecated `NXsample` `*_log` links (`NXV303`)**: **BREAKING** for consumers reading `/entry/sample/temperature_log` (or `/entry/sample/magnetic_field_log`): for `temperature`, link the `value` dataset as `/entry/sample/temperature` (`NX_FLOAT`) instead of deprecated `temperature_log`; for `magnetic_field`, link the `NXlog` group as `/entry/sample/magnetic_field` instead of deprecated `magnetic_field_log`.
- **Change `/entry/instrument/secop_description` from `NXnote` to `NXcollection` (`NXV401` on `NXnote:76`)**: **BREAKING** for consumers filtering `secop_description` by `NX_class == "NXnote"`: keep the path `/entry/instrument/secop_description` and its `type`, `description`, and UTF-8 `data` (`NX_CHAR`) datasets, but use `NXcollection` so the raw describe JSON remains readable in HDF5 viewers without violating `NXnote/data: NX_BINARY`.

### Out of Scope

- Distinguishing SECoP "read" vs. "config" parameters via `_signal_format` and splitting recordings into multiple `NXentry` groups when configuration changes (tracked in [#3](https://github.com/Bilchreis/secop-to-nexus/issues/3), to be explored in a separate OpenSpec change).
- Custom `NXV301` warnings for arbitrary SECoP module parameters and `@secop_*` / `@timestamp` / `@description` attributes, `NXinstrument/description`, `NXinstrument/firmware`, `NXV004` (no application definition), and `NXV702` (uppercase SECoP names).

## Capabilities

### New Capabilities
- `nexus-links`: Internal NeXus link serialization and `@target` attribute propagation on referenced groups and datasets.
- `secop-nexus-mapping`: Mapping rules for SECoP node metadata (`secop_description`), typed parameter logs/fields (`NXlog`, `NXcollection`, `NXsensor/value`), and `NXsample` quantity links.

### Modified Capabilities
<!-- No existing specs in openspec/specs/ yet -->

## Impact

- Affected source files:
  - `src/secop_to_nexus/nxs_base_classes/NXdtypes.py` (add `NX_INT8` support for boolean logs)
  - `src/secop_to_nexus/nxs_base_classes/NXobject.py` (stamp `@target` on `NXreference` targets)
  - `src/secop_to_nexus/datainfo.py` / `src/secop_to_nexus/mapping.py` (`secop_description` class, boolean/JSON log handling, `NXsensor/value` constant-collapse guard, `NXsample` non-deprecated links)
- Affected tests & documentation:
  - `tests/test_core_model.py`, `tests/test_mapping.py`, `README.md`
- Downstream consumers: `secant-service` NeXus exports (automatically benefits on next `secop-to-nexus` release; any consumer expecting `secop_description@NX_class == "NXnote"` or `/entry/sample/temperature_log` will see `NXcollection` and `/entry/sample/temperature` respectively).
