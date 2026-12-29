---
title: Leaflet-Geoman Free
description: "Release history and changelog for Leaflet-Geoman Free version."
---

## [2.20.10] - 2026-12-29

### Fixed

- Cut removes the portions of a line inside the drawn polygon. Line portions outside the polygon, inside its holes, or along its boundary remain.
- A line that only touches the drawn cut polygon at a point, or runs along its edge, stays in one piece. It was split at those points before.

## [2.20.9] - 2026-12-10

### Fixed

- Toolbar buttons disabled before their first render respond to clicks and action clicks after being enabled.
- `setLang(lang, override, fallback)` no longer overwrites the fallback language with the override, so switching back to the fallback shows its built-in text.
- `setGlobalOptions` replaces array options such as `snappingOrder` instead of merging them index by index.
- When several layers are equally close, snapping prefers the oldest layer again; the sort read an id that the distance result never had.
- A layer added to a group just before a temporary Geoman layer gets its group reference, so `syncLayersOnDrag: true` moves it with the group.
- `pm:*` events reach the groups a layer belongs to right after it changes groups, instead of the groups cached up to one second earlier.

## [2.20.8] - 2026-11-18

### Fixed

- Releasing a layer drag outside the map, or over an element that stops the event, ends the drag and restores map panning ([#1695](https://github.com/geoman-io/leaflet-geoman/pull/1695)).
- A layer that belongs to several groups with `syncLayersOnDrag: true` drags the layers of all of its groups, not only the last group's. A layer shared by two of those groups moves once.
- Finishing a polygon or cut with fewer than three distinct positions, a non-finite vertex, or an exactly collinear ring leaves the drawing open ([#1695](https://github.com/geoman-io/leaflet-geoman/pull/1695)).

## [2.20.7] - 2026-11-18

### Fixed

- The rotation angle (`getAngle`, `pm:rotate*` events) of an imported rotated rectangle is no longer off by a fraction of a degree. It was computed from container points rounded to whole pixels ([#1716](https://github.com/geoman-io/leaflet-geoman/pull/1716)).
- A layer removed from a FeatureGroup no longer drags along with that group's layers when `syncLayersOnDrag` is `true`. The layer kept its reference to the group ([#1717](https://github.com/geoman-io/leaflet-geoman/pull/1717)).
- A circle whose center is `NaN` or `Infinity` no longer throws while building its snap ring. A non-finite min radius returns the start point instead of an invalid `LatLng`.
- Cut and containment ignore a ring that contains `NaN` or `Infinity`, instead of throwing or deleting the polygon.
- `changeControlOrder(null)` no longer throws.

## [2.20.6] - 2026-11-04

### Fixed

- A marker, circle marker, or image overlay locked with `pm.setOptions({ draggable: false })` stays locked after drawing another shape, toggling edit mode, or entering drag mode. Toolbar edit still applies global options the layer has not set itself ([#1113](https://github.com/geoman-io/leaflet-geoman/issues/1113), [#1714](https://github.com/geoman-io/leaflet-geoman/pull/1714)).

## [2.20.5] - 2026-11-03

### Fixed

- Finding a vertex for cutting and snapping no longer skips latitude 0.
- `map.pm.setLang(null)` and other non-string language codes fall back to English instead of throwing.
- Draw, edit, cut, and rotate no longer throw on an empty ring, an empty hole, a non-finite circle radius or rectangle angle, a layer that is not on the map, or a non-array `ignoreShapes`. Global edit and rotate continue with the remaining layers.
- `changeControlOrder(null)`, a non-string `className`, and a non-Leaflet marker icon no longer throw while the toolbar is being built.

## [2.20.4] - 2026-10-21

### Changed

- Development dependency updates only. The public API is unchanged.

## [2.20.3] - 2026-10-20

### Added

- Add `map.pm.finishDraw()` to finish a valid active drawing programmatically ([#1100](https://github.com/geoman-io/leaflet-geoman/issues/1100)).

### Changed

- Replace `.nvmrc` with `mise.toml` and pin Node.js 24.21.0.

## [2.20.2] - 2026-09-21

### Fixed

- Allow text layers to be cleared with `setText('')`.
- Normalize compiler-contract fixture paths on Windows.

## [2.20.1] - 2026-09-11

### Changed

- Update dependencies with the configured seven-day supply-chain cooldown ([#1685](https://github.com/geoman-io/leaflet-geoman/pull/1685))

## [2.20.0] - 2026-06-23

### Added

- Extend `LeafletEventHandlerFnMap` with `pm:*` events in the TypeScript definitions for use with react-leaflet ([#1666](https://github.com/geoman-io/leaflet-geoman/pull/1666))

### Changed

- Ship a real, non-minified `leaflet-geoman.js` build alongside the minified bundle ([#1664](https://github.com/geoman-io/leaflet-geoman/pull/1664))
- Migrate package manager to pnpm with a 7-day dependency cooldown ([#1657](https://github.com/geoman-io/leaflet-geoman/pull/1657))
- Drop Node 18 support and update to Node 24 ([#1647](https://github.com/geoman-io/leaflet-geoman/pull/1647))
- Remove obsolete copyright and proprietary information ([#1648](https://github.com/geoman-io/leaflet-geoman/pull/1648))
- Update dependencies ([#1649](https://github.com/geoman-io/leaflet-geoman/pull/1649))

## [2.19.3] - 2026-04-10

### Fixed

- Bump dependencies and remove vulnerabilities ([#1643](https://github.com/geoman-io/leaflet-geoman/pull/1643))
- Add missing `source` and custom properties to event handlers in the TypeScript definitions ([#1646](https://github.com/geoman-io/leaflet-geoman/pull/1646))

## [2.19.2] - 2026-02-02

### Added

- Add touch-friendly marker placement hints on touch devices ([#1627](https://github.com/geoman-io/leaflet-geoman/pull/1627))

### Changed

- Replace ESLint and Prettier with oxlint and oxfmt ([#1629](https://github.com/geoman-io/leaflet-geoman/pull/1629))

### Fixed

- Allow polygon completion by self-snapping when `snappable` is `false` ([#1628](https://github.com/geoman-io/leaflet-geoman/pull/1628))
- Update TypeScript definitions to match implementation ([#1617](https://github.com/geoman-io/leaflet-geoman/pull/1617))
- Fix broken test for multi-line cut

## [2.19.1] - 2026-02-01

### Changed

- Bump lodash from 4.17.21 to 4.17.23 ([#1620](https://github.com/geoman-io/leaflet-geoman/pull/1620))
- Improve demo HTML with DevPanel, EventLogger, GeoJSONTools, LayerInspector, and StateInspector ([#1613](https://github.com/geoman-io/leaflet-geoman/pull/1613))

## [2.19.0] - 2025-12-12

### Added

- Add `exitModeOnEscape` option to exit active modes via Escape key ([#1612](https://github.com/geoman-io/leaflet-geoman/pull/1612))
- Add `finishOnEnter` option to finish drawing shapes with the Enter key ([#1612](https://github.com/geoman-io/leaflet-geoman/pull/1612))
- Add Vitest for unit testing and coverage support ([#1606](https://github.com/geoman-io/leaflet-geoman/pull/1606))

### Changed

- Bump turf to 7.x ([#1600](https://github.com/geoman-io/leaflet-geoman/pull/1600))
- Bump dependencies ([#1599](https://github.com/geoman-io/leaflet-geoman/pull/1599), [#1605](https://github.com/geoman-io/leaflet-geoman/pull/1605), [#1606](https://github.com/geoman-io/leaflet-geoman/pull/1606))
- Bump CI actions: actions/cache to v5, actions/checkout to v6, actions/setup-node to v6, softprops/action-gh-release to v2 ([#1607](https://github.com/geoman-io/leaflet-geoman/pull/1607), [#1608](https://github.com/geoman-io/leaflet-geoman/pull/1608), [#1609](https://github.com/geoman-io/leaflet-geoman/pull/1609), [#1610](https://github.com/geoman-io/leaflet-geoman/pull/1610))

### Fixed

- Fix CSS control border radius ([#1561](https://github.com/geoman-io/leaflet-geoman/pull/1561))
- Fix removing empty text with click on control ([#1570](https://github.com/geoman-io/leaflet-geoman/pull/1570))
- Prevent malformed HTML resulting from SVG file ([#1577](https://github.com/geoman-io/leaflet-geoman/pull/1577))
- Prevent the creation of an additional Marker when dragging a Marker in edit mode ([#1569](https://github.com/geoman-io/leaflet-geoman/pull/1569))
- After editing a vertex, alt-coordinate should be kept ([#1578](https://github.com/geoman-io/leaflet-geoman/pull/1578))
- Fix unmounting custom controls ([#1575](https://github.com/geoman-io/leaflet-geoman/pull/1575))
- Fix vertex dragging with markerlimit ([#1579](https://github.com/geoman-io/leaflet-geoman/pull/1579))
- Fix TypeScript definitions (pathOptions, optional options, Measurement) ([#1580](https://github.com/geoman-io/leaflet-geoman/pull/1580), [#1581](https://github.com/geoman-io/leaflet-geoman/pull/1581))
- Fix event listener for hint marker display ([#1604](https://github.com/geoman-io/leaflet-geoman/pull/1604))
- Fix `setLang` for ISO 639-3 language codes ([#1606](https://github.com/geoman-io/leaflet-geoman/pull/1606))

## [2.18.3] - 2025-01-16

### Fixed

- Fix CI release scripts

## [2.18.2] - 2025-01-16

### Fixed

- Improve CI release scripts

## [2.18.1] - 2024-12-29

### Fixed

- Fix circle outer-marker snapping not changing radius ([#1549](https://github.com/geoman-io/leaflet-geoman/pull/1549))

## [2.18.0] - 2024-12-13

### Added

- Add new option `snapVertex` to disable vertex snapping ([#1539](https://github.com/geoman-io/leaflet-geoman/pull/1539))
- Show HintMarker at the last position if `continueDrawing` is enabled ([#1536](https://github.com/geoman-io/leaflet-geoman/pull/1536))

### Changed

- Upgrade codebase and dependencies ([#1533](https://github.com/geoman-io/leaflet-geoman/pull/1533))

### Fixed

- Fix `setLang` to handle navigator.language formats such as "fr-FR" ([#1499](https://github.com/geoman-io/leaflet-geoman/pull/1499))
- Fix missing type definition `name` in `Action` ([#1514](https://github.com/geoman-io/leaflet-geoman/pull/1514))
- Rename `resizableCircle` to `resizeableCircle` ([#1518](https://github.com/geoman-io/leaflet-geoman/pull/1518))
- Fix snapping when polyline has only one coordinate ([#1526](https://github.com/geoman-io/leaflet-geoman/pull/1526))
- Fix dragging center marker of circle while snapping is disabled ([#1532](https://github.com/geoman-io/leaflet-geoman/pull/1532))
- Center text in TextLayer with CSS box-sizing ([#1509](https://github.com/geoman-io/leaflet-geoman/pull/1509))
- Allow removal of holes in polygons while maintaining the minimum vertex count ([#1475](https://github.com/geoman-io/leaflet-geoman/pull/1475))
- Remove temp layers after editing/removing ([#1534](https://github.com/geoman-io/leaflet-geoman/pull/1534))
- Only check self-intersection when `allowSelfIntersection` is false ([#1537](https://github.com/geoman-io/leaflet-geoman/pull/1537))
- Overwrite leaflet-interactive CSS while drawing for crosshair cursor ([#1538](https://github.com/geoman-io/leaflet-geoman/pull/1538))

## [2.17.0] - 2024-05-15

### Added

- Additional Control methods ([#1295](https://github.com/geoman-io/leaflet-geoman/pull/1295))
- Add fallback to English translation if translation is missing ([#1461](https://github.com/geoman-io/leaflet-geoman/pull/1461))
- Add sourcemaps to dist ([#1480](https://github.com/geoman-io/leaflet-geoman/pull/1480), [#1483](https://github.com/geoman-io/leaflet-geoman/pull/1483))
- Add Kyrgyz language support ([#1448](https://github.com/geoman-io/leaflet-geoman/pull/1448))

### Changed

- Updates esbuild to 8.56, prettier to 3.2.4 and swap to esbuild ([#1445](https://github.com/geoman-io/leaflet-geoman/pull/1445))
- Update translations pt_br and add translations pt_pt ([#1466](https://github.com/geoman-io/leaflet-geoman/pull/1466))
- Improve esbuild bundle script to watch css changes and output sourcemaps ([#1451](https://github.com/geoman-io/leaflet-geoman/pull/1451))
- Snap by priority to all shapes in a radius of 5px instead of to the nearest ([#1454](https://github.com/geoman-io/leaflet-geoman/pull/1454))

### Fixed

- Backport Pro changes into OSS ([#1490](https://github.com/geoman-io/leaflet-geoman/pull/1490))
- Remove `:focus` of marker-icon style to fix marker jumping while zooming ([#1488](https://github.com/geoman-io/leaflet-geoman/pull/1488))
- Prevent opening popup on ignored layers while drawing ([#1471](https://github.com/geoman-io/leaflet-geoman/pull/1471))
- Prevent drawing of rectangle when the corners have the same position ([#1470](https://github.com/geoman-io/leaflet-geoman/pull/1470))
- After disabling & enabling of button, don't call disable on the draw layer ([#1424](https://github.com/geoman-io/leaflet-geoman/pull/1424))
- Fix global keyboard and window listeners are not removed after the map is destroyed ([#1434](https://github.com/geoman-io/leaflet-geoman/pull/1434))
- Add translation of "rotateButton" in languages that lack it ([#1442](https://github.com/geoman-io/leaflet-geoman/pull/1442))
- Force `rotateEnabled()` to always return a boolean ([#1455](https://github.com/geoman-io/leaflet-geoman/pull/1455))

## [2.16.0] - 2024

### !! Breaking Changes !!

_This is only relevant for projects using very old versions of babel/webpack loaders_

This version introduces new build tools in the library build toolchain. More specifically we have swapped webpack for eslint. This has improved our build speeds and made the build pipeline simpler and easier to maintain going forward.
However the move to esbuild has also caused the library build assets (minified js files) to be compiled using a more modern version of ECMAScript. The current build files now use the [optional chaining](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining) ?. syntax and this can cause issues with projects using older versions of webpack/babel or similar loaders.

If you face issues with upgrading to version v2.16.0 we suggest that you upgrade your own loaders and build toolchain to a version compatible with modern ECMAScript syntax.

### Minor Changes 

* Add Kyrgyz translation: #1448

### Patches 

* Update translation for rotation button title: #1442
* Fix handling of drawing modes after disabling a control button: #1424
* Unbind global listeners after the map is removed: #1434
* Sort snapping layers by priority in a radius of 5px: #1454
* Force rotateEnabled() to always return a boolean: #1455

### Chores

* Updates esbuild to 8.56, prettier to 3.2.4 and fixes lint config (1444) and swap to esbuild by @mscno in https://github.com/geoman-io/leaflet-geoman/pull/1445

### Credits 

Huge thanks to @Falke-Design, @xiyuvi, @strfx and @plainheart for helping!

### New Contributors
* @mscno made their first contribution in https://github.com/geoman-io/leaflet-geoman/pull/1445
* @xiyuvi made their first contribution in https://github.com/geoman-io/leaflet-geoman/pull/1442
* @plainheart made their first contribution in https://github.com/geoman-io/leaflet-geoman/pull/1434

**Full Changelog**: https://github.com/geoman-io/leaflet-geoman/compare/2.15.0...2.16.0



## v2.15.0: Custom Rotation, More Events & Fixes

### Minor Changes 

- Allow custom rotation point via `setRotationCenter`: #1362
- Add `pm:intersect` event to Draw mode and refactor old intersection code: #1368
- Add onVertexClick to Rectangle, Circle and CircleMarker: #1367

### Patches 

- Auto Prettier on commit: #1413
- Fix Norwegian translation typos (lower case): #1322
- Update docs: #1360
- Update persian translation: #1387
- Update polish translation: #1365
- Remove autofocus from Text Layers: #1409
- Replace hard-coded Earth radius with `L.CRS.Earth.R`: #1406
- Draw.Rectangle now correctly returns corners of rotated rectangle: #1373
- Leaflet-Geoman now consistently uses crosshair as the cursor while drawing: #1410
- [Refactor] Extends Circle from CircleMarker: #1309
- Auto detect initial angle of Rectangle: #1370
- Update GlobalModes for Removal and Rotate + some little fixes: #1418
- Chore(docs): update docs website: 144c0c89a55a93f011d7b90170c7dee748de8189
- Chore(deps): Bump minimist from 1.2.5 to 1.2.8: #1325
- Chore(deps-dev): Bump webpack from 5.36.2 to 5.76.0: #1335
- Fix listen to layerremove instead of pm:remove to keep snapList updated: #1343
- Update lint config and lint all files: 62b6ee6377fc2ef6a7ec35903f53d27e65b3b949
- Chore(deps-dev): Bump postcss from 8.4.5 to 8.4.31: #1403
- Chore(deps-dev): Bump word-wrap from 1.2.3 to 1.2.4: #1381
- Use preferred tile.openstreetmap.org URL: #1393
- Fix disabling snapping with altKey: #1379
- Chore(deps): Bump tough-cookie and @cypress/request: #1414
- Chore(deps-dev): Bump @babel/traverse from 7.16.5 to 7.23.4: #1415
- Update node version: #1420

### Credits 

Huge thanks to @strfx, @Falke-Design, @andreasvatne, @cksadra, @artur1989, @0scvr, @AlimurtuzaCodes, @beig, and @Dimitar5555 for helping!

## v2.14.2

### Patches

- Fix map dragging after editing Text-Layer
- Fix multiple instances of Rotation
- Fix TypeScript translation


## v2.14.1: More events and helper functions + fixes

### Minor Changes

- 🇫🇮 Add Finnish translations
- 🇰🇷 Add Korean translation
- Add more text-layer events
- Add `setInitAngle` option for rectangles
- Add `setStyle` to Draw class to update style of currently drawn shape

### Patches

- Change `rotateEnabled` return type from `void` to `boolean`
- Optimize performance and prevent a Leaflet bug
- Fix rotation of newly added layer
- `getGeomanLayers()` now properly returns the scale help-layer
- Draw start now always puts first marker at the center of the map
- Update README with Pro options & title of test
- Chore(npm): add engines and nvmrc for easier node version handling

## v2.14.0: Various Fixes

### Minor Changes 

- 🇫🇮 Add Finnish translations: #1262
- 🇰🇷 Add Korean translation: #1268
- Add more text-layer events: #1265
- Add `setInitAngle` option for rectangles: #1260
- Add `setStyle` to Draw class to update style of currently drawn shape: #1290

### Patches 

- Change rotateEnabled return type void to boolean  (#1264): #1263
- Optimize performance and prevent Leaflet bug: #1277
- Fix rotation of new added layer: #1270
- Remove .only from tests: b7effdc37ea25792f54860fece6dd4b2ff6061da
- Doesn&#39;t return the rotation help-layer over getGeomanLayers(): #1287
- Draw start now always puts first marker at the center of the map: #1261
- Update Readme with Pro options &amp; title of test: #1291
- Chore(npm): add engines and nvmrc for easier node version handling: 7fcd102cc6250462e737a6b25a11f2f25a4f0099
- Move fixes from Pro code into OSS: #1280

### Credits 

Huge thanks to @masysma, @sundo-dylan, and @Falke-Design for helping!


## v2.13.1: Japanese, Leaflet 1.9.2 and more fixes

### Patches 

- Upgrade to Leaflet 1.9.2: #1239
- Fix auto-focus on text-layer: #1244
- Fix vertex remove of Multipolygon: #1243
- Change css to set .active style to direct children only: #1241
- Add version to TypeScript definition: #1238
- Fix opt-in for text-layer and add the text to its options: #1240
- Fix snapping when finishing draw on a segment of another layer: #1236
- TS Type Return Improvements: #1215
- Optimize isEmptyDeep for 300x performance improvement when dragging vertexes: #1230
- Avoid empty clientX and clientY values when dragging marker in mobile…: #1208
- Added Japanese translation: #1225
- Update Afghanistan translation: #1237
- Update Spanish translation: #1212
- Chore(deps): Bump terser from 5.10.0 to 5.15.1: #1249
- Chore(deps): Bump loader-utils from 1.4.0 to 1.4.1: #1254
- Chore(deps): Bump ansi-regex from 3.0.0 to 5.0.1: #1250
- Chore(deps): Bump minimatch from 3.0.4 to 3.1.2: #1255
- Chore(deps): Bump moment from 2.29.1 to 2.29.4: #1198

### Credits 

Huge thanks to @SuperPat45, @ByMykel, @Falke-Design, @TurtIeSocks, @drzhbe, @wvddrss, @na3shkw, and @cksadra for helping!


## v2.13.0: Add Text Layer Support & Fixes

### Minor Changes 

- Add Text Layer: #1120
![textlayer](https://assets.geoman.io//assets/text-layer.gif)


### Patches 

- Fix TS GlobalOptions: #1168
- Fix ALT + TAB / blur in Chrome: #1167
- Fix returning renderer for preferCanvas: #1166
- Enable disabled button incl. functions: #1165
- Fix: Update TS so that there is no error when compiling: #1155
- Set title on the buttonContainer instead of the icon: #1171
- Fixed error when call function disable/enable control button before initializing the control: #1143

### Credits 

Huge thanks to @Falke-Design, @jtsamper, and @vvlladd28 for helping!

## v2.12.0: Add New Events & Support Leaflet 1.8

### Minor Changes 

- Add new events `pm:dragenable`, `pm:dragdisable`, `pm:change`: #1112
- Update to Leaflet v1.8.0: #1140

### Patches 

- Improvement disable control button when change state we do not redraw panel: #1094
- Chore(deps): Bump moment from 2.29.1 to 2.29.2: #1135
- Remove engine: #1084
- Fix(canvas): properly detect canvas renderer when added manually: #1076
- Chore(deps): Bump nanoid from 3.1.30 to 3.2.0: #1085
- Fix(toolbar): Fixed redirect to another web page when clicking in the disabled control button: #1090
- Fix(editing): Fix isRelevant check for Drag and Edit Mode: #1107
- Fix(altitude): Keep altitude on latlng while dragging: #1108
- Fix(TypeScript): allow custom buttons in addControls: #1109
- Fix(cursorMarker): Fix visibility of cursorMarker: #1110
- Chore(deps): Bump minimist from 1.2.5 to 1.2.6: #1132
- Fix Marker &amp; Polyline TS: #1133

### Credits 

Huge thanks to @Falke-Design and @vvlladd28 for helping!
