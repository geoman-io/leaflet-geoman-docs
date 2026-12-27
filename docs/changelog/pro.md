---
title: Leaflet-Geoman Pro ⭐
description: "Release history and changelog for Leaflet-Geoman Pro version."
---
## v2.20.6 Fallback translations and option arrays
November 2026

- `setLang(lang, override, fallback)` no longer overwrites the fallback language with the override, so switching back to the fallback shows its built-in text.
- `setGlobalOptions` replaces array options such as `snappingOrder` instead of merging them index by index. This also covers the Pro options `snapGuidesAngles`, `requireContainment` and `preventIntersection`, which had their own workarounds. The stored array is a copy, so changing the passed array afterwards no longer changes the option.
- When several layers are equally close, snapping prefers the oldest layer again; the sort read an id that the distance result never had.
- A layer added to a group just before a temporary Geoman layer gets its group reference, so `syncLayersOnDrag: true` moves it with the group.
- `pm:*` events reach the groups a layer belongs to right after it changes groups, instead of the groups cached up to one second earlier.
- In global scale mode, a layer added just before a temporary or ignored layer gets scale handles too.

## v2.20.5 Drag release and group sync
November 2026

- Releasing a layer drag outside the map, or over an element that stops the event, ends the drag and restores map panning.
- A layer that belongs to several groups with `syncLayersOnDrag: true` drags the layers of all of its groups, not only the last group's. A layer shared by two of those groups moves once.
- Finishing a polygon or cut with fewer than three distinct positions, a non-finite vertex, or an exactly collinear ring leaves the drawing open.

## v2.20.4 Measurement and rotation accuracy
November 2026

- Polygon and rectangle measurements no longer count each ring twice. The perimeter was pushed once for a closed ring and again unconditionally.
- Rotation angles are no longer off by pixel rounding. `calcAngle` read corners with `latLngToContainerPoint`, which rounds to whole pixels, so an imported rotated rectangle got a skewed initial angle and was not axis-aligned after rotating back to 0°.
- A layer removed from a `FeatureGroup` no longer keeps dragging that group's layers along with `syncLayersOnDrag`. The `layerremove` handler passed the group instead of the removed layer and deleted from the wrong field, so the layer kept its stale parent-group reference.

## v2.20.3 Empty rings and non-finite input
November 2026

- Auto-trace no longer hangs when a traced ring has two identical consecutive vertices.
- Union, cut, containment, and measurement no longer throw when a polygon has an empty hole.
- `L.PM.Utils.getMeasurements()` no longer throws for a zero-area shape, including a circle with radius `0`.
- Split and cut no longer fail when a multi-line part has fewer than two positions.
- Global rotate and scale no longer throw when a polyline has no coordinates, or a rectangle ring is shorter than three corners. Later layers are still enabled.
- `map.pm.setLang(null)` falls back to English. `changeControlOrder` ignores a non-array. `addControls` ignores a position that is not a Leaflet corner.
- A non-finite angle, scale factor, or coordinate no longer throws during rotate, scale, move, or rectangle finish.
- MultiPolygon measurement from 2.20.2 is unchanged: the area is the sum of the parts.

## v2.20.2 MultiPolygon measurement
October 2026

- Calculate MultiPolygon measurement areas as the sum of their parts instead of treating later parts as holes ([#131](https://github.com/geoman-io/leaflet-geoman-pro/issues/131)).
- Replace `.nvmrc` with `mise.toml` and pin Node.js 24.21.0.

## v2.20.1 Bundle Fixes
September 2026

- Fixed the package build so `leaflet-geoman.js` is readable and `leaflet-geoman.min.js` is minified

## v2.20.0 Strict TypeScript Migration
September 2026

- Migrated the source, tests, demos, and build tooling to strict TypeScript
- Preserved the existing JavaScript entry points and package API
- Added package-consumer, declaration, and Leaflet class-contract type coverage
- Ported migration follow-up fixes for options, toolbar cleanup, and Leaflet compatibility

## v2.17.2 Dependency and CI Update
September 2026

- Updated dependencies under the configured supply-chain cooldown
- Explicitly install and verify the Cypress binary in CI

## v2.17.1 TypeScript Fixes
June 2026

- Fixed the TypeScript definitions so `map.pm.enableGlobalSplitMode()` and `map.pm.enableGlobalCopyLayerMode()` (and their companion `disable`/`toggle`/`enabled` methods) type-check correctly. `PMSplitMap` and `PMCopyLayerMap` are now part of the `PMMap` interface.

## v2.17.0 Tooling Modernization & Free 2.20.0
June 2026

- Migrated the package manager from npm to pnpm 11
- Switched linting and formatting from ESLint + Prettier to oxlint + oxfmt
- Added a 7-day supply-chain cooldown (`minimumReleaseAge`) for dependency resolution
- Requires Node.js 24+ (CI runs on Node 24.x and 26.x)
- Ported self-snap completion: polygons and lines can now be finished by snapping to the first point even when global snapping is disabled
- Ported touch-friendly marker placement hints for coarse-pointer (touch) devices
- Ported the latest TypeScript definition fixes from the Free version
- Bumped dependencies (lodash, `@turf/*`, TypeScript, esbuild)
- Merged all updates from [Leaflet-Geoman Free 2.20.0](https://github.com/geoman-io/leaflet-geoman/releases/tag/v2.20.0)

## v2.16.0 Merge Free 2.19.0
December 2025

- Added `exitModeOnEscape` global option to exit any active mode by pressing the `Escape` key
- Added `finishOnEnter` global option to finish drawing a shape with the `Enter` key
- Added `deleteControl(name)` method to `map.pm.Toolbar` to remove a control from the Toolbar
- Bumped Turf to 7.x and fixed the intersection logic
- Fixed multiple Split issues: Multipolygon splitting, intersection point on the border, splitting at coordinates `0,0`, and intersection offset
- Fixed `addVertexOnClick` not working together with `limitMarkersToCount`
- Updated the TypeScript definitions to include the latest Geoman Pro features
- Added Vitest for unit testing and coverage support
- Merged all updates from [Leaflet-Geoman Free 2.19.0](https://github.com/geoman-io/leaflet-geoman/releases/tag/v2.19.0)

## v2.15.0 Adding `pm:error` event
April 2025

- Fix handling the ratio conversion in scaleLayer (Breaking Change)
- New event `pm:error` is fired on the map when an Geoman error is thrown.


## v2.14.0 Adding cancel to Modes
Feburary 2025

- To the modes `Edit`, `Drag`, `Removal`, `Rotate`, `Scale`, `LineSimplification` we added a `cancel()` logic. 
  - New events: 
    - `pm:cancel` fired for the layer
    - `pm:globalcancel` fired if the cancel method of a global mode is executed.
    - `pm:undoremove` fired if a removed layer is added back to the map via cancel.
  - New methods:
    - `cancel()` for all Shapes
    - `cancelGlobalEditMode()`
    - `cancelGlobalDragMode()`
    - `cancelGlobalRemovalMode()`
    - `cancelGlobalRotateMode()`
    - `cancelGlobalScaleMode()`
    - `cancelGlobalLineSimplificationMode()`
  - Toolbar
    - The option `hideCancelActionOf` hides the `cancel` button for each mode in the Toolbar.
- Scaling fires `pm:update` and `pm:change` now too
- Updated Typscript-Types to the latest code
- Updated base to Leaflet-Geoman-Free version 2.18.3
- Fixed: Invalid splitting caused re-creation of the layer
- Fixed: closedPolygonEdge didn't worked well with removeLastVertex


## v2.13.0

### Features
October 2024

#### 1. Line Simplification Mode
![Line Simplification Feature](https://assets.geoman.io//assets/linesimplification-polygons.gif)

- Enables easy simplification of line and polygon geometry
- Global enable/disable methods added
- New toolbar button for quick access

#### 2. Copy Layer Mode
- Allows creation of copies of existing layers (points, lines, polygons)
- Global enable/disable methods implemented
- New toolbar button for easy activation

#### 3. Custom Shapes Mode
![Custom Shapes Feature](https://assets.geoman.io//assets/custom-shapes.gif)

- Enables drawing of predefined custom shapes
- Add/remove custom shapes to internal library
- Add custom shapes to toolbar for quick access
- Supports GeoJSON input and styling options

#### 4. Freehand Drawing Mode
- Enables intuitive freehand drawing of polygons or lines
- Configurable options for fill and styling
- Integrated into the toolbar with polygon/line switching

#### 5. Lasso Select Mode
![Lasso Select Feature](https://assets.geoman.io//assets/lasso-intersect.gif)
- Allows selection of multiple layers by drawing a freehand shape
- Multiple selection modes: append, subtract, reset
- Configurable options for selection behavior and styling

#### 6. Geofencing
![Geofencing Feature](https://assets.geoman.io//assets/geofence-containment.gif)

- Introduced advanced geofencing capabilities to prevent layer intersections and ensure containment
- Added global options for `preventIntersection` and `requireContainment`
- Implemented collision detection for various layer types including Marker, CircleMarker, Circle, Line, Polygon, Rectangle, Text, and ImageOverlay
- Applied geofencing rules to Draw Mode, Edit Mode, Drag Mode, Rotation, Scaling, Freehand Drawing, and Copy Layer operations
- Introduced visual feedback (red highlighting) for collision or containment violations
- Added new events: `pm:intersectionviolation` and `pm:containmentviolation` for violation detection
- Enabled fine-grained control over spatial constraints, improving map data accuracy and consistency

These new features significantly enhance Leaflet-Geoman's capabilities for map editing and interaction, providing users with more advanced tools for manipulating and creating geographical data.

## v2.12.0: Added Union and Difference Modes

- Add [Union feature](/modes/union-mode) that merges two layers into one
- Add [Difference feature](/modes/difference-mode) that subtracts one layer from another and returns the difference as a new layer
- Various bug fixes and improvements
- Merged all updates from [Leaflet-Geoman Free 2.17.0](https://github.com/geoman-io/leaflet-geoman/releases/tag/v2.17.0)

## v2.11.0: Added SnapGuides

### Features
Add SnapGuide feature that enables 90° guides while drawing and editing shapes

![Snap Guides Demo](https://assets.geoman.io//assets/snap-guides-fast.gif)

Snap Guides are a powerful tool to create precise geometries. They are especially useful when drawing or editing shapes. Exclusive for Leaflet-Geoman Pro ⭐



### Patches
* Add measurement translations for all languages
* Fix bug with snapping priority

## v2.10.0

- Merged all updates from [Leaflet-Geoman Free 2.15.0](https://github.com/geoman-io/leaflet-geoman/releases/tag/v2.15.0)


## v2.9.0

### Patches

- Merged all updates from [Leaflet-Geoman Free 2.14.1](https://github.com/geoman-io/leaflet-geoman/releases/tag/v2.14.1)
- `getGeomanLayers()` now properly returns the scale help-layer
- Cleanup polygon shape while drawing
- Fixed various pinning bugs
- Remove duplicated function pxRadiusToMeter
- Fix pinning bugs

## v2.8.1

### Features

#### Add a vertex by clicking on line
`addVertexOnClick`
```
map.pm.setGlobalOptions({addVertexOnClick: true});
```

#### Closed Polygon drawing
`closedPolygonEdge`
`closedPolygonFill`

```
map.pm.setGlobalOptions({
        closedPolygonEdge: true,
        closedPolygonFill: true
})
```

#### Circle cutting
New option `allowCircleCut` per default `true`
Or cut as Circle shape: `cutAsCircle: true` / `map.pm.enableDraw('CutCircle')`

#### AutoTracing

Control: `autoTracingOption`
Options: `autoTracing`, `autoTraceMaxZoom`, `autoTraceMaxDistance`

```
map.pm.setGlobalOptions({autoTracing: true});
```

![AutoTracing Demo](https://assets.geoman.io//assets/auto-tracing.gif)

## v2.8.0

### Features

- Merge OSS 2.13.0 (Add Text Layer Support & Fixes)


## v2.7.0

### Minor Changes 

- Moved tests for Pro features into seperate files and fix an error with measurement: #41
- Listen on layer remove event while scaling - remove temp layer: #42
- Feature/oss 2.11.4: #40
- Merge OSS 2.12: #44

### Patches 

- Fix Tooltip test: #43


## v2.6.0


### Features

#### Add Scale Mode

Scale mode allows you to scale shapes by dragging a corner of the shape. 


### Minor Changes 

- Update from OSS version 2.11.2: #39
- Enhance Split with latest OSS improvements: #38

### Patches 

## v2.5.0

### Minor Changes 

*Split*
![geoman-pro-split](https://assets.geoman.io//assets/split.gif)

*Measurement*
![geoman-pro-measurement](https://assets.geoman.io//assets/measurement-demo.gif)


- Snapping now works on circle border: #587
- Harmonize Drag Events for Markers and Circle Center: #591
- CircleMarkers are now editable in size and Layers can be snapped to circle border: #603
- Add Greek Translation: #611
- Add option to hide middle markers . Fixes #411: #615
- Add Powerful Toolbar Customizations . Fixes #614: #602
- Added function to get all Geoman layers: #625
- Toolbar Blocks can now be positioned independently: #626
- Shape fix in events: #643
- Add Hungarian translation: #647
- Add Split feature: #19
- Merge OSS 2.7.0 &amp; Split &amp; Measurement: #21
- Split fixes: #22
- Merge Leaflet-Geoman 2.8.0: b19f5a50ad4f02400be8f68d0b23b28b4d20530a
- Measurment CleanUp: 7994440f63ecc572de61bfe5449671c377799188
- Fix open Points like translation, imperial, TODOs: 975fa62061a974341144ce73df1837b1d48ee40d
- Fix typo: #637
- Replace difference and intersection from turf: #633
- Cut edit event: #624
- Add Merge Options: d6d682a37303e3ae1707047d3d37a8fa33c04a18
- Update Readme: 52d19214850c6513d5b924362863ab2bea5f8db7
- Add a small test: 97c7877e269451f9ff661504cf27683ee36d920a
- Add Mesasurement imperial format: 329680856609aecaa6d91137680f0d835924a6fa
- Fix Testing Bug: #658
- Merge pull request #655 from geoman-io/develop: a3e389b4f61bda11c27108f3ee85af70e609d8a9
- Merge OSS 2.7.0: db932e29bb3c7c1a31136f0d28aca30923621ba1
- Review fixes: d111cb0f7370a3b9594897f741e8ee89fa7def77
- Add support for multi-polygon: 43489065455b180dcb87ba697dce9f75640c71cf
- Close Tooltip while dragging: 33f925f4ff7415af07ffccb6a85e372a425a9f0d
- Merge OSS with Split &amp; Master: 3b36d4ccc1c6b51fa96a08e1fee1c0d3da2e36ac
- Merge branch &#39;measure&#39; into develop: 9a049d2390f18f002776273cc9d6515af46b1cd6
- Merge Measurement: ceba6014b85fa456126150487d40a53a0551ee7d
- Updated some dependencies: 5679397040aa1782bdb699ffad45de99cc011be1

### Patches 

- Updated Swedish translations: #571
- CSS Corner fix: #570
- Changing drag cursor behavior if preferCanvas is true. Fixes #528: #590
- Fix Marker SNap Behaviour when Drag Mode was previously enabled.: #577
- Updated Russian language: #581
- Updated Russian language   (#600): #581
- Fix Bug with preventMarkerRremoval . Fixes #576: #597
- Fix css for toolbar / controls on the right side: #601
- Updated documentation . Fixes #525, fixes #574: #593
- Marker drag check . Fixes #567: #594
- Support multiple self intersection . Fixes #455: #592
- Fix Prevention Of Draw-Finish when Self Intersection is forbidden: #548
- Fix Ghost Layers after cut: #598
- Remove Polygon on Vertex Removal if there are less than 3 vertices left . Fixes #606: #613
- Fix cutPolygon typo. Fixes 620: 8880b1f2a58c9f99d7b3720762bd29abdeafb53b
- Fix finishOn dblclick bug . Fixes #631: #632
- Fix Circle Drag Bug . Fixes #617: #623
- Fix bug when circle is the only layer on the map: #627
- Create LICENSE.md: 47cd94eee9f18707d769f5ea7f520099aa903869
- Typo drag -&gt; removal: a957555f8f56d0539765497fbfb88c37cba59467

### Credits
