# Changelog

All notable changes to this package will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [8.0.20] - 2026-12-21

### Changed
- Require UGUI 16.3.2 and Workflow.Default 15.0.6.

## [8.0.19] - 2026-12-21

### Changed

- Require Workflow.Default 15.0.5 to keep sample prefabs out of automatic import.

## [8.0.18] - 2026-12-08

### Changed
- Copy the captured minimap render texture on the GPU (`Graphics.CopyTexture`) when the platform supports render-texture-to-texture copies, instead of reading pixels back to the CPU and re-uploading them (about 199 ms to 11 ms for a 6400×6400 capture in the editor). Falls back to `ReadPixels` otherwise.

## [8.0.17] - 2026-12-06

### Fixed
- Create captured minimap sprites with a full-rect mesh so runtime capture no longer traces the texture outline (about 0.5 s on a mini PC while loading a round).

## [8.0.16] - 2026-12-03

### Changed
- Align exact package dependencies to Foundation 12.0.2, UGUI 16.3.1, Workflow-Default 15.0.4.

## [8.0.15] - 2026-10-31

### Changed
- Align exact dependencies to UGUI 16.3.0 and Workflow.Default 15.0.3.

## [8.0.14] - 2026-10-31

### Changed
- Align exact dependencies to UGUI 16.2.0 and Workflow.Default 15.0.2 for the ContentSizeFitter2 package migration.

## [8.0.13] - 2026-10-30

### Changed
- Update the Workflow.Default dependency to 15.0.1 for the UIEditor play-mode arrangement guard fix.

## [8.0.12] - 2026-10-30

### Changed
- Update the Workflow.Default dependency to 15.0.0.

## [8.0.11] - 2026-10-30

### Changed
- Align the Workflow.Default dependency to 14.0.0 after the UIEditor rename. No runtime code changes.

## [8.0.10] - 2026-10-30

### Changed
- Align the Workflow.Default dependency to 13.1.1. No runtime code changes.

## [8.0.9] - 2026-10-30

### Changed
- Align the Workflow.Default dependency to 13.1.0. No runtime code changes.

## [8.0.8] - 2026-10-30

### Changed
- Align the Workflow.Default dependency to 13.0.1. No runtime code changes.

## [8.0.7] - 2026-10-30

### Changed
- Require Workflow.Default 13.0.0 after the UILayoutEditor component integration. No runtime code changes.

## [8.0.6] - 2026-10-27

### Changed
- Align the exact Workflow Default dependency to 12.1.0. No runtime code changes.

## [8.0.5] - 2026-10-27

### Changed
- Align exact dependencies to foundation 12.0.1, ugui 16.1.2, workflow.default 12.0.2. No runtime code changes.

## [8.0.4] - 2026-10-26

### Changed
- Align the exact Workflow Default dependency to 12.0.1. No runtime code changes.

## [8.0.3] - 2026-10-26

### Changed
- Align exact dependencies to Foundation 12.0.0, UGUI 16.1.1 and Workflow Default 12.0.0. No runtime code changes.

## [8.0.2] - 2026-10-19

### Changed
- Aligned exact dependencies to UGUI 16.1.0 and Workflow Default 11.0.2. No runtime code changes.

## [8.0.1] - 2026-10-04

### Changed
- Aligned UGUI and Workflow Default dependencies to the current releases.

## [8.0.0] - 2026-10-04

### Changed
- Breaking: moved namespaces and assembly names from `ParkMinPackages.Workflow.Minimap` to `ParkMinDev.UPM.Workflow.Minimap` while preserving namespace suffixes and asset GUIDs.
- Updated package references, assembly friend declarations, serialized type identifiers, and final dependency versions.
- Added previous type-location metadata where applicable and preserved existing MovedFrom history.

## [7.0.6] - 2026-10-04

### Changed
- Standardized package identity and display name as `com.parkmindev.upm.workflow.minimap` / `ParkMinDev.UPM.Workflow.Minimap`.
- Synchronized own-package dependency versions for this release; C# namespaces and assembly names remain unchanged.

## [7.0.5] - 2026-10-04

### Changed
- Renamed the repository to UPM-Workflow-Minimap and updated repository links without changing the Unity package identity, namespaces, assemblies, or asset GUIDs.
- Updated ParkMin dependency repository URLs and synchronized their final release versions in parkmin-upm.json.

## [7.0.4] - 2026-10-04

### Changed
- Moved repository links and dependency URLs to ParkMinDev while preserving the package identity.
- Replaced repository dependency metadata with parkmin-upm.json and aligned ParkMin dependency release versions.

## [7.0.3] - 2026-10-01

### Fixed
- Aligned the Workflow.Default dependency declaration with release 10.0.4.

## [7.0.2] - 2026-10-01

### Fixed
- Aligned the Workflow.Default dependency declaration with release 10.0.3.

## [7.0.1] - 2026-10-01

### Fixed
- Aligned ParkMin dependency declarations with the release versions: com.parkminpackages.foundation 10.1.2, com.parkminpackages.ugui 15.0.2, com.parkminpackages.workflow.default 10.0.2.

## [7.0.0] - 2026-08-30

### Breaking Changes
- Renamed the minimap fit, fit-update, smoothing, and target-tracking components to feature-based APIs.
- Moved `MiniMapUI`, `MiniMapElementUI`, and `MiniMapMarkerUI` into the `Components.UIs` namespace.
- Removed `IShowHideUI` from `MiniMapMarkerUI`.

### Changed
- Migrated minimap UI logic components to owner-based Foundation features.
- Updated Foundation to `10.0.0`, Workflow.Default to `10.0.0`, and UGUI to `13.0.0`.

## [6.0.0] - 2026-08-28

### Breaking Changes
- Replaced marker-specific creation, removal, collection, container, and coordinate APIs with generalized minimap element APIs.
- Required separate map and overlay element containers as direct children of `MiniMapUI`.
- Changed `MiniMapMarkerUI` to inherit from `MiniMapElementUI` and own its view refresh behavior.

### Added
- Added `MiniMapElementUI` and `MiniMapElementLayer` for extensible map and overlay elements.
- Added public world-to-map and world-to-overlay coordinate conversions.

### Changed
- Synchronized the minimap image and map element container from world dimensions while keeping overlay elements independent from map scale and rotation.

## [5.0.0] - 2026-08-25

### Breaking Changes
- Replaced the C# auto-run fitting and tracking controllers with dependency-validated Unity components.
- Extracted smoothing from `MiniMapUI` into `MiniMapUISmoother` and changed `IMiniMapUI` view properties to read-only values controlled through setter methods.
- Replaced direct marker target assignment with explicit `MiniMapMarkerUI.Initialize()` lifecycle management.
- Removed `IAutoRunController` and the previous object-based minimap controller implementations.

### Added
- Added `MiniMapUIFitter`, `MiniMapUIFitUpdater`, `MiniMapUISmoother`, and `MiniMapUITargetTrackingUpdater` components.
- Added serialized-field classification for required dependencies, injectable dependencies, and settings.

### Changed
- Migrated `MiniMapCamera` editor updates to `IR3Updatable` and simplified its cached camera, world-center, and output-size calculations.
- Updated `MiniMapUI` marker registration, initialization, and view refresh flow.

## [4.3.0] - 2026-08-23

### Added
- Added a read-only marker collection and `ClearMarkers()` for bulk marker removal.

## [4.2.0] - 2026-08-22

### Added
- Added `MiniMapUI.SnapToTargetView()` to immediately complete the current smoothed view transition and update markers.

## [4.1.0] - 2026-08-22

### Added
- Added direct-child validation for the minimap image and marker container during initialization.

### Changed
- Configured the marker container to stretch across `MiniMapUI` and render after the minimap image.

### Fixed
- Initialized marker visibility state to match its initially visible GameObject.

## [4.0.0] - 2026-08-22

### Changed
- Changed `MiniMapUI.Initialize()` to require an explicit `MiniMapCamera` argument.
- Removed the serialized camera reference and public camera property from `MiniMapUI`.
- Kept start-time initialization by resolving the camera with the matching actor ID.

## [3.0.0] - 2026-08-22

### Changed
- Renamed `MiniMapMarker` to `MiniMapMarkerUI` and updated the marker APIs exposed by `MiniMapUI`.
- Added the custom editor icon metadata to `MiniMapMarkerUI`.

## [2.0.0] - 2026-08-22

### Added
- Added `IAutoRunController` for shared automatic-update attachment and disposal behavior.
- Added automatic bottom-to-top fitting with world or ratio padding overloads and static-target optimization.

### Changed
- Converted the bottom-to-top fitting and target-tracking controllers from `MonoBehaviour` components to constructor-injected C# classes.
- Moved UI logic controllers from `Components/UILogics` to `Objects/UILogics`.

## [1.0.0] - 2026-08-22

### Added
- Added `MiniMapCamera` with editor preview, runtime capture data, layer filtering, and configurable output resolution.
- Added `MiniMapUI` with world-space centering, rotation, view-height control, optional smoothing, and marker management.
- Added `MiniMapMarker` with static-target caching, rotation modes, out-of-bounds modes, and reactive bounds state.
- Added bottom-to-top fitting and target-tracking controllers for fixed and dynamically framed minimap views.

## [0.1.0] - 2026-08-21

### Added
- Added the initial Unity package structure and assembly definitions.
- Added package metadata, documentation, tests, samples, and dependency metadata scaffolding.
