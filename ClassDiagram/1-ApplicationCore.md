# Class Diagram 1 — Application Core & Orchestration

This diagram is the "namespace/overview" view of MAPS.ME (omim): it centers on **`Framework`** (`map/framework.hpp`), the single facade that the platform UI shells (Android Java, iOS Objective-C++/Swift) talk to. Sitting above the engine libraries, `Framework` *owns* every engine and manager as members (`drape_ptr`, `unique_ptr`, or by value) and *uses* the process-wide singletons (`osm::Editor`, `Platform`). It also implements a set of delegate interfaces so the engines can call back into it without knowing about one another. The classes below are drawn from the real omim source tree and show representative attributes and methods only — the deep internals of each engine are the subject of the other diagrams.

```mermaid
%%{init: {'theme':'neutral','themeVariables':{'fontSize':'13px','fontFamily':'Inter, Helvetica, Arial, sans-serif'}}}%%
classDiagram
direction LR

%% ===== Central orchestrator (map module) =====
class Framework {
  <<map>>
  -m_drapeEngine : drape_ptr~DrapeEngine~
  -m_featuresFetcher : FeaturesFetcher
  -m_storage : Storage
  -m_infoGetter : unique_ptr~CountryInfoGetter~
  -m_searchAPI : unique_ptr~SearchAPI~
  -m_routingManager : RoutingManager
  -m_bmManager : unique_ptr~BookmarkManager~
  -m_trafficManager : TrafficManager
  +CreateDrapeEngine(factory, params) void
  +GetDrapeEngine() ref_ptr~DrapeEngine~
  +SetRenderingEnabled(factory) void
  +OnRecoverSurface(width, height, recreate) void
  +GetRoutingManager() RoutingManager
  +GetBookmarkManager() BookmarkManager
  +GetSearchAPI() SearchAPI
  +GetStorage() Storage
  +LoadBookmarks() void
  +RegisterAllMaps() void
  +ShowSearchResults(results) size_t
  +GetCountryIndex(pt) CountryId
  +SaveEditedMapObject(obj) SaveResult
  +SetViewportCenter(pt, zoom, isAnim) void
  +GetCurrentPlacePageInfo() Info
}

%% ===== Rendering engine (drape_frontend) =====
class DrapeEngine {
  <<drape_frontend>>
  -m_frontend : drape_ptr~FrontendRenderer~
  -m_backend : drape_ptr~BackendRenderer~
  -m_threadCommutator : drape_ptr~ThreadsCommutator~
  -m_textureManager : drape_ptr~TextureManager~
  -m_viewport : Viewport
  +SetModelViewCenter(centerPt, zoom, isAnim, track) void
  +UpdateUserMarks(provider, firstTime) void
  +AddSubroute(subroute) DrapeID
  +RemoveSubroute(subrouteId, deactivate) void
  +EnableTraffic(trafficEnabled) void
  +SetRenderingEnabled(factory) void
  +RecoverSurface(width, height, recreate) void
}

%% ===== Routing orchestration (map module) =====
class RoutingManager {
  <<map>>
  -m_routingSession : RoutingSession
  -m_drapeEngine : DrapeEngineSafePtr
  -m_currentRouterType : RouterType
  -m_bmManager : BookmarkManager*
  -m_drapeSubroutes : vector~DrapeID~
  +BuildRoute(timeoutSec) void
  +FollowRoute() void
  +CloseRouting(removeRoutePoints) void
  +SetRouter(type) void
  +AddRoutePoint(markData) void
  +GetRouteFollowingInfo(info) bool
  +SetDrapeEngine(engine, is3dAllowed) void
}

%% ===== User content (map module) =====
class BookmarkManager {
  <<map>>
  -m_categories : CategoriesCollection
  -m_bookmarks : BookmarksCollection
  -m_tracks : TracksCollection
  -m_drapeEngine : DrapeEngineSafePtr
  -m_selectedTrackId : TrackId
  +GetEditSession() EditSession
  +CreateBookmarkCategory(data, autoSave) MarkGroupId
  +GetBookmark(markId) Bookmark
  +DeleteBookmark(bmId) void
  +LoadBookmarks() void
  +SetDrapeEngine(engine) void
  +NotifyChanges() void
}

%% ===== Search facade (map module, wraps search::Engine) =====
class SearchAPI {
  <<map>>
  -m_engine : search_Engine
  -m_delegate : Delegate
  +SearchEverywhere(params) void
  +SearchInViewport(params) void
  +ShowViewportSearchResults(begin, end, clear) void
  +OnViewportChanged(rect) void
  +CancelAllSearches() void
}

%% ===== Map download / registration (storage module) =====
class Storage {
  <<storage>>
  -m_countries : CountryTree
  -m_downloader : MapFilesDownloader
  -m_queue : Queue
  +DownloadNode(countryId) void
  +DeleteNode(countryId) void
  +GetNodeAttrs(countryId, attrs) void
  +RegisterAllLocalMaps(justDownloaded) void
  +Subscribe(change, progress) int
}

class CountryInfoGetter {
  <<storage>>
  +GetRegionCountryId(pt) CountryId
  +GetRegionsCountryId(pt, closest) void
  +RegionIdByName(name) RegionId
  +IsBelongToRegions(pt, ids) bool
}

%% ===== Feature model / MWM data source (indexer module) =====
class FeaturesFetcher {
  <<indexer>>
  -m_dataSource : DataSource
  +RegisterMap(localFile) RegResult
  +DeregisterMap(countryFile) bool
  +GetDataSource() DataSource
  +Clear() void
}

%% ===== OSM in-app editor (osm namespace, singleton) =====
class Editor {
  <<osm>>
  +Instance() Editor
  +SaveEditedFeature(obj) SaveResult
  +GetEditedFeature(fid, obj) bool
  +GetFeatureStatus(fid) FeatureStatus
  +CreateNote(latLon, fid, note) void
}

%% ===== Platform abstraction (platform module, singleton) =====
class Platform {
  <<platform>>
  +WritableDir() string
  +ResourcesDir() string
  +GetReader(file) ModelReader
  +RunTask(thread, task) void
  +ConnectionStatus() EConnectionType
}

%% ===== Live traffic overlay (map module) =====
class TrafficManager {
  <<map>>
  -m_drapeEngine : DrapeEngineSafePtr
  -m_state : TrafficState
  +SetEnabled(enabled) void
  +UpdateViewport(screen) void
  +SetDrapeEngine(engine) void
}

%% ===== Selected-object descriptor (place_page namespace) =====
class Info {
  <<place_page>>
  -m_buildInfo : BuildInfo
  -m_featureId : FeatureID
  +GetTitle() string
  +IsBookmark() bool
  +GetID() FeatureID
}

%% ===== Ownership (composition) — Framework owns every engine/manager =====
Framework "1" *-- "0..1" DrapeEngine : owns drape_ptr
Framework "1" *-- "1" RoutingManager : owns member
Framework "1" *-- "1" BookmarkManager : owns unique_ptr
Framework "1" *-- "1" SearchAPI : owns unique_ptr
Framework "1" *-- "1" Storage : owns member
Framework "1" *-- "1" CountryInfoGetter : owns unique_ptr
Framework "1" *-- "1" FeaturesFetcher : owns member
Framework "1" *-- "1" TrafficManager : owns member
Framework "1" o-- "1" Info : current selection

%% ===== External dependencies (association) — used, not owned =====
Framework ..> Editor : delegates edits
Framework ..> Platform : file & network I/O

%% ===== Cross-manager wiring — engines handed a non-owning DrapeEngine ref =====
RoutingManager "1" --> "0..1" DrapeEngine : pushes subroutes
BookmarkManager "1" --> "0..1" DrapeEngine : renders marks & tracks
TrafficManager "1" --> "0..1" DrapeEngine : traffic overlay
RoutingManager --> BookmarkManager : route-point marks

%% ===== Data access — renderer, search & editor read the feature index =====
DrapeEngine --> FeaturesFetcher : reads vector features
SearchAPI --> FeaturesFetcher : queries features
SearchAPI --> CountryInfoGetter : region context
Editor --> FeaturesFetcher : reads original features
Storage ..> CountryInfoGetter : shares country tree
```

## Key classes and relationships

**`Framework` (facade / orchestrator).** The heart of the diagram. It composes (`*--`) each engine as an owned member: the renderer (`drape_ptr<DrapeEngine>`, `0..1` because it is created lazily on surface-attach and destroyed on surface-loss), the routing orchestrator (`RoutingManager` by value), user content (`unique_ptr<BookmarkManager>`), the search facade (`unique_ptr<SearchAPI>`), the download engine (`Storage` + `unique_ptr<CountryInfoGetter>`), the vector-map data source (`FeaturesFetcher`), and the `TrafficManager`. It merely *associates* (`..>`) with the two process-wide singletons — `osm::Editor::Instance()` and `Platform` — which it does not own. It also aggregates (`o--`) a current `place_page::Info` describing whatever object the user last selected.

**`DrapeEngine` (rendering).** Owned by `Framework` as a `drape_ptr`, but handed out as a non-owning `ref_ptr` / `DrapeEngineSafePtr` to every manager that needs to draw its own overlay. Hence the three `-->` associations from `RoutingManager` (subroutes), `BookmarkManager` (bookmark icons and track polylines) and `TrafficManager` (colored traffic), each with `0..1` multiplicity because those references are null while rendering is disabled. `DrapeEngine` in turn reads geometry from `FeaturesFetcher` through its internal `MapDataProvider`.

**`RoutingManager` / `BookmarkManager` / `SearchAPI` / `TrafficManager` (map-module managers).** Each is a thin coordinator over a deeper engine (`routing::RoutingSession`, the KML collections, `search::Engine`, live-traffic state). `RoutingManager` depends on `BookmarkManager` because route start/finish/intermediate points are stored as user marks. `SearchAPI` reads candidate features from `FeaturesFetcher` and resolves regions through `CountryInfoGetter`.

**`Storage` + `CountryInfoGetter` (storage).** `Storage` downloads, registers and deletes per-country MWM files; `CountryInfoGetter` maps a geographic point to the country/region that must be downloaded, so `Framework::GetCountryIndex(pt)` and the router both consult it. Successful downloads are registered into the `FeaturesFetcher` data source so the renderer and search can immediately use the new map.

**`FeaturesFetcher` (indexer).** The shared read layer over all registered MWM files — the common data source that the renderer, search and editor all read from, which is why it is the convergence point of several `-->` data-access edges.

**`osm::Editor` and `Platform` (singletons).** Drawn with association (`..>`) rather than composition to make explicit that they are global instances the `Framework` reaches into (for saving OSM edits and for file/network/threading abstraction) rather than objects it constructs and owns.