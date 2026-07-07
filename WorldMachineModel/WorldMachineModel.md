# MAPS.ME World Model Requirements Specification

## Introduction

Hundreds of millions of people need to find their way through the physical world at the precise moments when a reliable internet connection is least available: a traveler landing in a foreign country before buying a local SIM, a hiker crossing a national park with no cellular coverage, a driver descending into a tunnel or a mountain valley, an aid worker operating in a disaster zone, or a privacy-conscious commuter who does not want every trip logged to a remote server. For all of them, cloud-dependent navigation fails exactly where it is needed most — signal drops, data-roaming charges accumulate, and a spinning "loading map" indicator is worse than useless. MAPS.ME (the open-source *omim* engine) is the machine built to close this gap: a fully offline, cross-platform maps and navigation application that renders vector maps, searches and geocodes places, and computes turn-by-turn routes for cars, pedestrians, cyclists and transit riders entirely on the device, from crowd-sourced OpenStreetMap data that the user has downloaded ahead of time. The engine core, written in portable C++ and orchestrated by the central `Framework` class, is shared across Android (Java), iOS (Objective-C++/Swift) and desktop shells; it assumes the network is an unreliable convenience rather than a dependency, treats the phone's GPS and local storage as its primary inputs, and lets travelers contribute corrections back to OSM when connectivity does return. This document specifies the world in which MAPS.ME must operate, the requirements it must satisfy in that world, and the technical specifications by which it satisfies them.

## 1. World (Environmental Context)

The following statements are declarative facts and assumptions about the environment in which the system is deployed. They describe conditions the system does not control but must accommodate.

### 1.1 Connectivity & Network Environment

- Internet connectivity is intermittent, metered, or entirely absent for extended periods during the primary use scenarios (foreign travel, wilderness, tunnels, ships, remote regions).
- When connectivity exists, it is frequently expensive (data-roaming tariffs) or bandwidth-constrained (2G/EDGE, congested Wi-Fi), so bulk data transfer must be a deliberate, user-initiated act rather than a continuous background assumption.
- Network availability is not correlated with the moment of need: a user typically has good connectivity at home or a hotel (planning time) but poor or no connectivity while actually navigating.
- Any server the application might contact (map-tile hosting, OSM API, statistics endpoints) may be unreachable, slow, or return partial responses, and the application cannot assume graceful server behavior.
- Map data, once downloaded, remains valid and usable indefinitely without any further network contact; OpenStreetMap-derived map files change slowly (weekly/monthly cadence) rather than in real time.

### 1.2 Device Environment

- The system runs on consumer smartphones and tablets with heterogeneous, frequently modest hardware: multi-core ARM CPUs, mobile GPUs supporting OpenGL ES 2.0/3.0 (Android) or Metal (iOS), and 2–8 GB of RAM.
- On-device persistent storage is finite and shared with photos, other apps and the OS; a full-country or full-continent map set can occupy several gigabytes, so storage is a scarce, user-managed budget.
- The device is battery-powered; sustained GPU rendering, GNSS polling and CPU-heavy pathfinding all draw down a limited energy reserve, and the OS may throttle or suspend the app to conserve power.
- The operating environment is fragmented across OS versions and vendors (many Android API levels, several iOS versions), each with its own lifecycle, permission model, filesystem layout and graphics context behavior.
- The graphics surface is volatile: the OS can destroy and recreate the rendering context on rotation, backgrounding, or memory pressure, without warning and independently of application state.

### 1.3 Geospatial Data Environment

- The authoritative map data is OpenStreetMap, a crowd-sourced dataset of variable completeness, accuracy and freshness that differs dramatically between well-mapped cities and sparsely mapped rural regions.
- Geographic reality is continuous and spherical, whereas the device screen is a flat raster; positions must be projected (Mercator) and quantized to finite integer coordinate grids for storage and rendering.
- OSM features carry free-form `key=value` tags, multilingual name variants, and inconsistent schemas, so the data model must tolerate missing, duplicated, or contradictory attributes.
- The world is partitioned into countries and sub-regions of very unequal size and data density; there is no single uniform "map file" but a tree of downloadable regional units.
- Map data has a definite age; roads, addresses, business names and turn restrictions drift out of date, and users in the field are often the first to observe the discrepancy.

### 1.4 User & Mobility Environment

- Users move through the world by multiple modes — driving, walking, cycling, and public transit — each with different speeds, permissible ways, turn rules and guidance needs.
- Users interact with the device while in motion and frequently distracted (driving, walking a busy street), so interaction must tolerate glances, single taps, and audio-only feedback.
- Users span many languages, scripts and locales; a query, a place name, and a spoken turn instruction may each be in a different language from the others.
- Users plan opportunistically: they may set up bookmarks and download regions with connectivity, then execute the trip hours or days later with none.
- User trust depends on the map matching what they see out the window; a single wrong turn instruction or a missing road erodes confidence in the whole system.

### 1.5 Physical & Positioning Environment

- The device's position is estimated from GNSS (GPS/GLONASS/Galileo/BeiDou), Wi-Fi and cell signals; accuracy varies from a few meters in open sky to tens of meters or complete loss in urban canyons, forests, tunnels and indoors.
- Positioning updates arrive as a noisy, irregular stream with latency, jitter, occasional outliers, and gaps, rather than as a clean continuous track.
- Device heading/compass readings are subject to magnetic interference and calibration drift, especially inside vehicles.
- Physical structures (buildings, terrain, bridges) systematically bias signal reflection and multipath, so raw fixes must be reconciled against the road network rather than trusted verbatim.
- Signal reacquisition after a tunnel or a cold start takes time, during which the last known good position is the only available estimate.

### 1.6 Regulatory, Licensing & Distribution Environment

- OpenStreetMap data is licensed under the Open Database License (ODbL), which permits redistribution and offline use but imposes attribution and share-alike obligations on derived databases.
- The application is distributed through platform app stores (Google Play, Apple App Store) whose policies constrain permissions, background behavior, content and update mechanics.
- Some jurisdictions restrict the distribution, resolution, or offset of map data; regional availability of map downloads may be legally constrained.
- User privacy is subject to regulation (e.g., GDPR) and to user expectation; location data is sensitive and users increasingly prefer that it never leave the device.
- Contributions submitted back to OpenStreetMap must conform to the OSM API contract, editing etiquette and account/authentication requirements.

## 2. Requirements (System Needs)

Each requirement states a capability the system shall provide, immediately followed by a measurable success criterion.

### 2.1 Offline Map Rendering

**R2.1.1** The system shall render a vector map of any downloaded region entirely from on-device data, with no network access required.
**Success Criteria**: 100% of map tiles for a downloaded region render with zero network requests; a cold map open displays first visible tiles in ≤ 1.5 s on mid-range 2018-class hardware.

**R2.1.2** The system shall maintain smooth, interactive rendering during pan, zoom, and rotate gestures.
**Success Criteria**: Sustained ≥ 30 fps (target 60 fps) during continuous pan/zoom on reference hardware, with input-to-visual latency ≤ 33 ms.

**R2.1.3** The system shall support scale-dependent styling from world overview to street level, including 3D building extrusion and perspective ("3D") navigation views.
**Success Criteria**: At least 20 discrete zoom levels rendered with level-appropriate feature selection; perspective mode toggles without dropping below 30 fps.

### 2.2 Offline Search & Discovery (Geocoding)

**R2.2.1** The system shall resolve free-text place, address, and category queries against downloaded map data without network access.
**Success Criteria**: First result batch returned in ≤ 300 ms for a single-MWM query; ≥ 95% of well-formed city/street/POI queries return the intended feature in the top 5 results.

**R2.2.2** The system shall interpret special query forms — geographic coordinates, Plus Codes, and postcodes — and return direct matches.
**Success Criteria**: 100% of syntactically valid coordinate/Plus Code/postcode inputs are recognized and resolved to a point without invoking full geocoding.

**R2.2.3** The system shall rank results by relevance using query match, distance to the user/viewport, and feature importance, and shall stream results incrementally to the UI.
**Success Criteria**: Results delivered in ≥ 1 progressive batch with the first batch (top-N, N ≥ 10) within 300 ms; ranking honors a configurable minimum inter-result distance so duplicates are suppressed.

### 2.3 Routing & Turn-by-Turn Navigation

**R2.3.1** The system shall compute point-to-point and multi-checkpoint routes offline for car, pedestrian, bicycle, and transit profiles.
**Success Criteria**: A 100 km intra-region car route computes in ≤ 3 s on reference hardware; profile switching triggers a full recomputation using only local data.

**R2.3.2** The system shall provide turn-by-turn guidance with visual and spoken instructions, matching the user's live position onto the route.
**Success Criteria**: Voice/visual maneuver prompt issued ≥ 1 maneuver ahead; on-route position match maintained to within road-lane accuracy (≤ 10 m lateral) when GNSS accuracy permits.

**R2.3.3** The system shall detect off-route deviation and perform a fast local reroute without a full re-search where possible.
**Success Criteria**: Off-route detected within ≤ 3 successive deviating fixes; adjustment reroute completes in ≤ 1 s when the previous route can be spliced, falling back to full recomputation otherwise.

**R2.3.4** The system shall report actionable failure states, including missing map data, so the user can act (e.g., download more maps).
**Success Criteria**: 100% of unroutable requests return a specific `RouterResultCode` (e.g., `NeedMoreMaps`, `RouteNotFound`, `StartPointNotFound`) surfaced as a distinct user-facing message.

### 2.4 Map Data Download & Management

**R2.4.1** The system shall let users browse a hierarchical catalog of countries/regions and download individual map units on demand.
**Success Criteria**: Region catalog and per-region size shown before download; user can queue, pause, resume and cancel any download.

**R2.4.2** The system shall perform resumable, integrity-checked downloads that tolerate connection loss.
**Success Criteria**: An interrupted download resumes from the last completed chunk without re-fetching completed bytes; 100% of completed files pass integrity verification before activation.

**R2.4.3** The system shall register downloaded maps into the live data source and prompt users to update stale maps.
**Success Criteria**: A newly downloaded region becomes searchable/routable/renderable without app restart; out-of-date regions are flagged with an available-update indicator.

### 2.5 Positioning & Tracking

**R2.5.1** The system shall consume the platform location stream and display a live, smoothed user-position indicator with heading.
**Success Criteria**: Position marker updated at ≥ 1 Hz when fixes are available; visually smoothed to eliminate jitter while keeping displayed lag ≤ 1 s behind the true fix.

**R2.5.2** The system shall extrapolate position between fixes and reconcile raw fixes against the road/route graph during navigation.
**Success Criteria**: Smooth marker motion maintained through fix gaps of up to 3 s via extrapolation; matched position snapped to the followed route within lane accuracy.

**R2.5.3** The system shall record GPS tracks and support speed-camera and speed-limit awareness during guidance.
**Success Criteria**: Track points logged with ≤ 1 s spacing while recording; speed-camera warning issued ≥ 300 m before the camera and over-limit state flagged within 1 update cycle.

### 2.6 Bookmarks & User Content

**R2.6.1** The system shall let users create, categorize, edit and delete bookmarks and tracks, persisted locally and organized into named categories.
**Success Criteria**: Create/edit/delete reflected on the map within ≤ 100 ms; 100% of user content persisted across app restarts without loss.

**R2.6.2** The system shall import and export user content in a standard interchange format and render it as an overlay on the map.
**Success Criteria**: KML/KMZ import and export round-trips without data loss for supported fields; imported categories render bookmark icons and track polylines immediately after load.

**R2.6.3** The system shall index bookmarks as a searchable source so users can find their own saved places offline.
**Success Criteria**: A newly created bookmark is discoverable via search within one indexing cycle; bookmark hits are interleaved into normal search results.

### 2.7 Map Editing (OSM Contribution)

**R2.7.1** The system shall let users edit existing map objects and create new ones (POIs) in place, storing edits locally until they can be uploaded.
**Success Criteria**: Edits are applied to the local view immediately and survive offline for an unbounded period until upload; 100% of pending edits retained across restarts.

**R2.7.2** The system shall upload accumulated edits to OpenStreetMap when connectivity and authentication are available, honoring the OSM API contract.
**Success Criteria**: Authenticated upload succeeds for well-formed edits with a per-object result status; conflicting/rejected edits are reported individually and retained for retry.

### 2.8 Cross-Platform Portability, Performance & Resource Budgets

**R2.8.1** The system shall share a single C++ engine core across Android, iOS and desktop, exposing one orchestration façade to each platform UI shell.
**Success Criteria**: ≥ 90% of engine logic (rendering, search, routing, storage) compiled from shared C++; platform shells interact only through the `Framework` API surface.

**R2.8.2** The system shall survive OS-driven graphics-context loss and app lifecycle transitions without losing application state.
**Success Criteria**: Surface destroy/recreate on rotation or backgrounding restores rendering with 0 loss of viewport, route, or bookmark state.

**R2.8.3** The system shall operate within mobile memory, storage and battery budgets and reduce work under power constraints.
**Success Criteria**: Steady-state map browsing holds resident memory within platform limits with no unbounded growth; idle map throttles redraw to conserve battery; a low-power mode reduces non-essential rendering work.

## 3. Specifications (Technical Implementation)

Each specification prescribes concrete algorithms, data structures, formats and thresholds used to satisfy the requirements above.

### 3.1 MWM Vector Map Format & Feature Data Source

Map data is packaged as per-region **MWM** (Map With Metadata) binary containers, one per country/sub-region node in the storage tree. Each MWM holds vector features (points, polylines, polygons) with OSM-derived typed tags, multilingual names, and geometry stored at multiple **geometry scales** (generalization levels) so that coarse geometry is read at low zoom and detailed geometry at high zoom. Features are spatially indexed for fast bounding-box queries and carry a compact type encoding resolved against a shared classificator. The `indexer` layer exposes this through a `FeaturesFetcher`/`DataSource`, which the rest of the engine (rendering, search, routing) queries by rect and scale. `Framework` owns the `FeaturesFetcher` (`m_featuresFetcher`) and registers/deregisters MWMs via `RegisterAllMaps()` / `DeregisterAllMaps()`, mapping screen points to regions with `GetCountryIndex(m2::PointD)`. Coordinates are stored in a projected Mercator space quantized to a fixed-precision integer grid; features carry both geometry and metadata sections so a single file serves rendering, geocoding and routing.

### 3.2 Drape Rendering Pipeline (OpenGL ES / Metal)

Rendering is performed by the **Drape** engine (`df::DrapeEngine`), owned by `Framework` as a `drape_ptr` and created on surface attach via `Framework::CreateDrapeEngine(contextFactory, DrapeCreationParams&&)`. Drape runs a two-thread pipeline connected by a `ThreadsCommutator` message bus: the **BackendRenderer** (resource/upload thread) reads features via a `MapDataProvider`/`ReadManager`, batches them into GPU geometry `RenderBucket`s keyed by `TileKey` using a `BatchersPool`, and flushes them forward; the **FrontendRenderer** (render thread) consumes `FlushRenderBucket` messages, sorts them into depth-ordered `RenderLayer`s against an `OverlayTree`, processes touch/scale/rotate through a `UserEventStream`, and executes a per-frame `RenderScene` loop drawing 2D, 3D-building (via a dedicated framebuffer), overlay, user-mark, route, traffic and transit layers with shaders from a `gpu::ProgramManager`. Both renderers derive from `BaseRenderer` (message queue + `IRoutine` worker + context lifecycle hooks). Visible tiles are chosen by `ResolveTileKeys(screen)` and requested through the commutator; stale tiles are dropped via `CheckTileGenerations`. Context loss is handled by `SetRenderingDisabled`/`SetRenderingEnabled` and `OnRecoverSurface(w, h, recreateContextDependentResources)`, which rebuild GPU resources (`TextureManager`, `GlyphGenerator`, framebuffers) without discarding application state. An idle-frame counter throttles redraws to conserve battery when the view is static.

### 3.3 MapCSS → drules Styling

Cartographic appearance is defined in **MapCSS** stylesheets compiled offline into a binary **drules** (drawing-rules) resource keyed by feature type and zoom level. At render time each feature's classificator type is looked up against the drules to obtain line/area/symbol/caption rendering primitives, colors, widths, priorities (depth) and font/icon references for the current zoom. This decouples data (MWM) from presentation, supports light/dark and navigation day/night themes, and lets the same feature draw differently across the ≥ 20 zoom levels. Glyph rasterization for multilingual captions is handled by the shared `GlyphGenerator`, and symbols are packed in a texture atlas managed by `TextureManager`.

### 3.4 Offline Geocoding: Token Index, Pipeline & Ranking

Search is provided by `search::Engine`, an async thread-pool façade owning per-worker `Processor` contexts and a mutex-guarded message queue; `Framework` calls `Engine::Search(SearchParams)` and receives a `weak_ptr<ProcessorHandle>` for cooperative cancellation (`base::Cancellable`). Each `Processor` tokenizes the query into `m_tokens` + trailing `m_prefix`, attempts special interpretations first (`SearchCoordinates`, `SearchPlusCode`, `SearchPostcode`, `SearchByFeatureId`), then drives a four-stage pipeline: the **Geocoder** matches query tokens against per-MWM feature-name search tries and category tries (inverted indexes) and resolves locality/street/house-number structure, emitting candidate feature ids as `PreRankerResult`s; the **PreRanker** deduplicates, applies distance/nearby thresholds, sorts by a cheap pre-rank (distance to pivot + importance) and forwards top-N (`m_batchSize`) batches; the **Ranker** (`Ranker::AddPreRankerResults` → `UpdateResults` → `MakeRankerResults`) computes full relevance, resolves a display address via `ReverseGeocoder` + `RegionInfoGetter`/`LocalityFinder`, scores name/locale match through a `KeywordLangMatcher`, and produces `search::Result`s with highlight ranges honoring `m_limit` and `m_minDistanceBetweenResultsM`; the **Emitter** collects `Results` and invokes the `SearchParams` `onResults` callback for incremental UI delivery. Bookmarks are indexed as an additional searchable source. Geocoding runs in `GoEverywhere` or `GoInViewport` mode depending on search context.

### 3.5 Offline Routing: IndexRouter, A* over the Index Graph

Routing is orchestrated by `routing::RoutingSession` (owned by `Framework` via `RoutingManager`), which runs a `SessionState` state machine (`NoValidRoute` → `RouteBuilding` → `RouteNotStarted` → `OnRoute` → `RouteFinished`, with `RouteNeedRebuild`/`RouteRebuilding` branches). `RoutingSession::BuildRoute(checkpoints, guides, timeoutSec)` delegates to **`AsyncRouter`**, a worker-thread wrapper that runs the heavy search off the UI thread, supersedes in-flight requests via a `RouterDelegateProxy`, and reports back through `ReadyCallbackOwnership`. The concrete `IRouter` is **`IndexRouter`**, which selects a `VehicleType`, builds an `IndexGraphStarter` over a `WorldGraph`, and runs `AStarAlgorithm` decomposed into per-MWM **subroutes** using leaps-only / joints / no-leaps modes (a contraction-hierarchy-like acceleration over the offline OSM index graph, derived from OSRM-style preprocessed data), estimating edge costs with an `EdgeEstimator` and reconstructing maneuvers with a `DirectionsEngine`. Fast rerouting uses `IndexRouter::AdjustRoute`, splicing the current position onto the cached `SegmentedRoute` (`m_lastRoute`) via `m_lastFakeEdges` before falling back to a full `DoCalculateRoute`. Outcomes are reported as `RouterResultCode` (`NoError`, `RouteNotFound`, `NeedMoreMaps`, `StartPointNotFound`, etc.). `RoutingManager` renders results by pushing subroutes to Drape (`AddSubroute`, handles tracked in `m_drapeSubroutes`) and starts guidance with `FollowRoute()`.

### 3.6 Position Matching, Extrapolation & Turn Notifications

Live location arrives as `location::GpsInfo` from a platform GNSS abstraction and is forwarded to `RoutingSession::OnLocationPositionChanged`. During `OnRoute`, `MatchLocationToRoute` projects the fix onto the route (`m_proj`/`EdgeProj`), updating `m_lastGoodPosition`, passed distance and completion; drift beyond threshold increments `m_moveAwayCounter` and, once exceeded, transitions to `RouteNeedRebuild` (firing `ChangeSessionStateCallback`). Between fixes, `RoutingManager`'s `extrapolation::Extrapolator` and `df::MyPositionController` smooth marker motion, while `tracking::Reporter`/`ArchivalReporter` log the track. Turn-by-turn prompts are produced by `RoutingSession::GenerateNotifications` via a `turns::sound::NotificationManager` (locale set through `SetTurnNotificationsLocale`), and a `SpeedCameraManager` checks upcoming cameras and `IsSpeedLimitExceeded()`. `MatchTraffic` maps the matched segment to a `traffic::SpeedGroup` for colored guidance. The UI reads guidance via `RoutingManager::GetRouteFollowingInfo(FollowingInfo&)`.

### 3.7 Storage: Country Tree, Chunked Resumable Download & Registration

Map data management is handled by `storage::Storage` plus a `CountryInfoGetter`, both owned by `Framework`. Storage models the world as a tree of country/region nodes, each mapping to one downloadable MWM plus size and version metadata. Downloads are fetched over HTTP in **chunks** through the `platform` networking abstraction, written to a temporary file and **resumed** from the last completed offset after connection loss; on completion the file is integrity-verified (size/hash and version compatibility) before being atomically activated. Newly activated MWMs are registered into the live `FeaturesFetcher`/`DataSource` via `Framework::RegisterAllMaps()` so they immediately become renderable, searchable and routable with no restart. Stale regions are detected by comparing local version against catalog version and flagged for update. The storage tree also drives the `NeedMoreMaps` routing feedback: when `IndexRouter` reports absent regions, `AbsentRegionsFinder` maps missing coverage back to downloadable nodes.

### 3.8 Platform Abstraction, Lifecycle & Resource Budgets

A `platform` layer abstracts filesystem paths, HTTP networking, GNSS/location callbacks, threading and GUI hooks behind one interface per OS (Android/iOS/desktop), so the shared C++ core is unaware of the host. Platform UI shells (Android Java, iOS Objective-C++/Swift) talk only to `Framework`, which implements the cross-engine delegate interfaces (`SearchAPI::Delegate`, `RoutingManager::Delegate`, `PositionProvider`, `power_management::PowerManager::Subscriber`) so engines call back through the orchestrator without knowing about one another. Graphics-context lifecycle is driven by the shell: on surface loss/restore it calls `Framework::SetRenderingDisabled(destroySurface)` / `SetRenderingEnabled(contextFactory)` and `OnRecoverSurface(w, h, recreateContextDependentResources)`, rebuilding only GPU-dependent resources while preserving viewport, route and bookmark state. A `power_management::PowerManager` observes battery/power state and scales back non-essential rendering and background work in low-power conditions; the Drape idle-frame counter and tile-generation checks bound GPU work, while per-thread message queues bound memory. User content is persisted as local **KML/KMZ** files loaded/saved asynchronously by `BookmarkManager` (`LoadBookmarks`/`SaveBookmarks`), with mutations batched through an `EditSession` and flushed via `NotifyChanges()`.

### 3.9 OSM In-App Editing & Upload

In-app edits are handled by the `osm::Editor` subsystem, reached through `Framework::CreateMapObject(point, type, EditableMapObject&)` and `Framework::SaveEditedMapObject(EditableMapObject)` (returning an `osm::Editor::SaveResult`). Edits — attribute changes to existing features and newly created POIs — are stored locally as pending changes in an XML edit journal, applied immediately to the rendered view as an overlay on top of the read-only MWM data, and retained across restarts for an unbounded offline period. When connectivity and OSM authentication (OAuth) are available, pending changes are serialized to the OpenStreetMap XML change format and uploaded via the OSM API as changesets, with a per-object result status; conflicts or rejections are reported individually and kept for retry. All redistributed and edited data honors the OpenStreetMap ODbL attribution and share-alike terms.