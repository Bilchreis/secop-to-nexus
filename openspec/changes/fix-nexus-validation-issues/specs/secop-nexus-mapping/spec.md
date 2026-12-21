# Spec Delta

## Purpose

Defines NeXus-compliant mapping rules for SECoP node descriptions, typed parameter logs and constant fields, and sample environment quantity links.

## ADDED Requirements

### Requirement: Raw SECoP describe message is stored in an NXcollection
The raw SECoP describe message SHALL be stored at `/entry/instrument/secop_description` as an `NXcollection` group containing UTF-8 string datasets `type` (`"application/json"`), `description`, and `data` (the JSON-encoded describe message).

#### Scenario: Describe JSON stored as readable UTF-8 text without type warnings
- **WHEN** a NeXus file is generated for any SEC node
- **THEN** `/entry/instrument/secop_description` has `NX_class == "NXcollection"`
- **AND** `/entry/instrument/secop_description/data` is a readable UTF-8 string dataset containing the serialized describe JSON
- **AND** `/entry/instrument/secop_description/type` equals `"application/json"`

### Requirement: Changing boolean parameters are stored as int8 inside NXlog
When a SECoP boolean parameter (scalar or uniform numeric array of booleans) changes value over time and is stored in an `NXlog`, its `value` dataset SHALL be stored as signed 8-bit integers (`int8`, `0` for `False` and `1` for `True`) while preserving `@secop_datainfo`.

#### Scenario: Changing scalar boolean parameter
- **WHEN** a boolean parameter has recorded values `[False, True, False]`
- **THEN** `<module>/<param>_log` has `NX_class == "NXlog"`
- **AND** `<module>/<param>_log/value` has HDF5 dtype `int8` with values `[0, 1, 0]`
- **AND** `<module>/<param>_log/value@secop_datainfo` retains the original boolean datainfo JSON

#### Scenario: Constant boolean parameter remains NX_BOOLEAN
- **WHEN** a boolean parameter never changes its recorded value and is written as a plain field (not an `NXlog`)
- **THEN** `<module>/<param>` is stored as an HDF5 boolean dataset (`NX_BOOLEAN`)

### Requirement: Changing JSON-encoded structured or ragged parameters are stored in NXcollection
When a changing parameter is serialized as JSON strings (`@secop_encoding == "json"`, such as tuples, structs, ragged arrays, or unparseable datainfo), its time series SHALL be stored at `<module>/<param>_log` as an `NXcollection` group (not `NXlog`) containing `time` (relative seconds with `@units = "s"` and `@start`), `value` (UTF-8 JSON string array with `@secop_encoding = "json"` and `@secop_datainfo`), and optional `description`.

#### Scenario: Changing ragged array or struct parameter
- **WHEN** a parameter has changing ragged array or struct values (e.g., `_mass` or `_mid_descriptor`)
- **THEN** `<module>/<param>_log` has `NX_class == "NXcollection"`
- **AND** `<module>/<param>_log/time` holds relative timestamps in seconds with `@start`
- **AND** `<module>/<param>_log/value` holds one JSON string per timestamp with `@secop_encoding == "json"`

#### Scenario: Constant JSON-encoded parameter remains a plain scalar string field
- **WHEN** a JSON-encoded structured parameter never changes its recorded value (and its name is not reserved)
- **THEN** it continues to be written as a plain scalar UTF-8 string field `<module>/<param>` with `@secop_encoding == "json"`

### Requirement: Non-float constant `value` on NXsensor stays in `value_log`
Because `NXsensor/value` is defined as `NX_FLOAT` in NeXus, a constant `value` parameter on an `NXsensor` group SHALL only be collapsed into the plain `<module>/value` field when its column type is floating-point (`NX_FLOAT`). Constant non-float `value` parameters on an `NXsensor` (such as `int`, `enum`, `bool`, or JSON-encoded values) SHALL remain in `<module>/value_log` (an `NXlog` for numeric/int8 values, or an `NXcollection` for JSON values) and SHALL NOT generate an `NXdata` plot.

#### Scenario: Constant integer or enum `value` on an NXsensor
- **WHEN** an `NXsensor` module has a constant `int` or `enum` `value` parameter (e.g., `spectrum` or `queue_cycle`)
- **THEN** `<module>/value` is NOT created
- **AND** `<module>/value_log` is created as an `NXlog` holding the `int64` value(s) and timestamp(s)
- **AND** no `<module>/data` `NXdata` plot is created for the constant `value_log`

#### Scenario: Constant float `value` on an NXsensor
- **WHEN** an `NXsensor` module has a constant `double` or `scaled` `value` parameter (e.g., `field`)
- **THEN** `<module>/value` is created as a plain `float64` field with `@timestamp` and `@description`
- **AND** no `<module>/value_log` or `<module>/data` group is created

#### Scenario: Constant non-float `value` on an NXactuator
- **WHEN** an `NXactuator` module has a constant `int` or `double` `value` parameter
- **THEN** collapsing behavior for `NXactuator` is unaffected (only `NXsensor/value` enforces `NX_FLOAT`)

### Requirement: Sample quantity links avoid deprecated NXsample group names
In `/entry/sample`, links to the highest-importance measuring module for a sample quantity SHALL avoid deprecated NIAC `NXsample` group names: `temperature` with a changing log SHALL link `/entry/sample/temperature` to the log's `value` dataset, `magnetic_field` with a changing log SHALL link `/entry/sample/magnetic_field` to the `NXlog` group, other quantities with a changing log SHALL link `/entry/sample/<quantity>_log`, and constant-field quantities SHALL link `/entry/sample/<quantity>`.

#### Scenario: Sample temperature with changing log
- **WHEN** a node has a sample temperature sensor (`T_sample`) with a changing `value_log`
- **THEN** `/entry/sample/temperature` is a link to `/entry/instrument/T_sample/value_log/value`
- **AND** `/entry/sample/temperature_log` does NOT exist

#### Scenario: Sample magnetic field with changing log
- **WHEN** a node has a sample magnetic field sensor (`B_sample`) with a changing `value_log`
- **THEN** `/entry/sample/magnetic_field` is a link to `/entry/instrument/B_sample/value_log`
- **AND** `/entry/sample/magnetic_field_log` does NOT exist

### Requirement: Default plot selection follows updated sample links
The `@default` chain SHALL continue to select the main sample quantity's plotted module whether its `/entry/sample` link targets a `value` dataset (such as `temperature`) or an `NXlog` group (such as `magnetic_field`).

#### Scenario: Default plot selects sample temperature sensor
- **WHEN** a node has a plotted sample temperature sensor (`T_sample`) linked via `/entry/sample/temperature`
- **THEN** `/entry/instrument@default` equals `"T_sample"`
- **AND** `/entry/instrument/T_sample@default` equals `"data"`
