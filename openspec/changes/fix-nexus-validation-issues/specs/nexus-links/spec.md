# Spec Delta

## Purpose

Defines how internal NeXus links are represented in serialized trees and written HDF5 files so that both HDF5 link resolution and NeXus `@target` conventions are satisfied.

## ADDED Requirements

### Requirement: Internal links carry a canonical `@target` attribute on their target object
Whenever an internal link references a group or dataset within the same NeXus file, the referenced target group or dataset SHALL carry a `@target` attribute equal to its own canonical absolute HDF5 path (e.g., `/entry/instrument/T_sample/value_log/value`).

#### Scenario: Dataset link inside NXdata
- **WHEN** an `NXdata` group links to an `NXlog`'s `value` and `time` datasets
- **THEN** the `NXdata/value` and `NXdata/time` entries are internal soft links to the respective datasets
- **AND** the target `value` and `time` datasets each have a `@target` attribute equal to their absolute HDF5 path
- **AND** reading `@target` through the soft link returns that same path

#### Scenario: Group link inside NXenvironment
- **WHEN** an `NXenvironment` group links to an `NXsensor` or `NXactuator` group under `/entry/instrument`
- **THEN** the referenced sensor or actuator group has a `@target` attribute equal to its absolute HDF5 path (e.g., `/entry/instrument/T_reg`)

#### Scenario: Link target is referenced multiple times
- **WHEN** the same group or dataset is referenced by more than one internal link (for example, both `NXdata` and `NXsample`)
- **THEN** the target object carries a single `@target` attribute equal to its canonical absolute HDF5 path

#### Scenario: Unreferenced objects do not receive `@target`
- **WHEN** a group or dataset is not targeted by any internal link
- **THEN** it SHALL NOT have a `@target` attribute added automatically

#### Scenario: Reference used only as an attribute value
- **WHEN** a reference is serialized as an attribute value (such as `@default`) rather than a child link
- **THEN** it resolves to the target path string and does NOT require stamping `@target` on the referenced object
