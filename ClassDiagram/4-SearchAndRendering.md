# Class Diagram 4 — Offline Search & Rendering Engines

## Introduction

A user standing in an airport with no signal types "coffee" into MAPS.ME and, a heartbeat later, sees ranked cafés drawn as tappable pins over a smoothly scrolling map — all computed on-device from map files already on disk. Two engines cooperate to make that moment happen, and both are pure consumers of the same offline data substrate. The **search subsystem** (`search::Engine → Processor → Geocoder → PreRanker → Ranker → Emitter`) turns a text query plus spatial context into a ranked `Results` list by matching tokens against the name/category tries baked into each downloaded MWM file. The **Drape rendering engine** (`DrapeEngine → FrontendRenderer + BackendRenderer` over a `ThreadsCommutator` message bus) turns the same MWM vector features, keyed per `TileKey`, into GPU geometry and paints the visible viewport frame by frame. This diagram places the two clusters side by side to make one architectural truth visible: they are independent, thread-decoupled pipelines that never call each other, yet both bottom out on the shared, read-only `DataSource` that abstracts the locally stored OpenStreetMap-derived map data. Understanding this shared dependency — and the asynchronous, worker-thread design each engine uses to keep the UI responsive while reading that data — is essential to reasoning about MAPS.ME's fully offline behaviour.

## Class Diagram

```mermaid
%%{init: {"theme":"neutral", "themeVariables": {"fontSize":"14px", "fontFamily":"Inter, Segoe UI, Helvetica, sans-serif"}}}%%
classDiagram
direction LR

%% ============================================================
%% (a) OFFLINE SEARCH CLUSTER — async facade + query pipeline
%% ============================================================

class Engine {
  +m_suggests : vector~Suggest~
  +m_contexts : vector~Context~
  +m_threads : vector~SimpleThread~
  -m_messages : queue~Message~
  -m_shutdown : bool
  +Search(SearchParams params) weak_ptr~ProcessorHandle~
  +SetLocale(string locale) void
  +ClearCaches() void
  +CacheWorldLocalities() void
  -MainLoop(Context ctx) void
  -DoSearch(SearchParams p, shared_ptr~ProcessorHandle~ h, Processor proc) void
}

class Processor {
  +m_query : string
  +m_tokens : QueryTokens
  +m_viewport : RectD
  +m_position : optional~PointD~
  +m_isCategorialRequest : bool
  -m_geocoder : Geocoder
  -m_preRanker : PreRanker
  -m_ranker : Ranker
  -m_emitter : Emitter
  +Search(SearchParams params) void
  +SetQuery(string query) void
  +SetViewport(RectD viewport) void
  +SearchCoordinates() void
  +SearchPlusCode() void
  -InitGeocoder(GeocoderParams gp, SearchParams sp) void
  -InitRanker(GeocoderParams gp, SearchParams sp) void
  +IsCancelled() bool
}

class Geocoder {
  +m_params : Params
  +m_localitiesCaches : LocalitiesCaches
  +GoEverywhere() void
  +GoInViewport() void
  +SetParams(Params params) void
}

class PreRanker {
  -m_results : vector~PreRankerResult~
  -m_batchSize : size_t
  +AddResult(PreRankerResult r) void
  +Filter(bool viewportSearch) void
  +UpdateResults(bool lastUpdate) void
}

class Ranker {
  -m_preRankerResults : vector~PreRankerResult~
  -m_reverseGeocoder : ReverseGeocoder
  -m_emitter : Emitter
  +Init(Params p, GeocoderParams gp) void
  +AddPreRankerResults(vector~PreRankerResult~ batch) void
  +UpdateResults(bool lastUpdate) void
  +MakeResult(RankerResult r, bool needAddress, bool needHighlight) Result
  +Finish(bool cancelled) void
}

class Emitter {
  -m_results : Results
  -m_onResults : OnResults
  +AddResult(Result result) void
  +Emit() void
  +GetResults() Results
}

class SearchParams {
  +m_query : string
  +m_inputLocale : string
  +m_viewport : RectD
  +m_position : optional~PointD~
  +m_mode : Mode
  +m_maxNumResults : size_t
  +m_onStarted : OnStarted
  +m_onResults : OnResults
}

class Result {
  +m_name : string
  +m_address : string
  +m_id : FeatureID
  +m_center : PointD
  +m_rank : uint8_t
  +GetString() string
  +GetFeatureCenter() PointD
  +GetResultType() Type
}

%% ============================================================
%% (b) DRAPE RENDERING CLUSTER — facade + two-thread pipeline
%% ============================================================

class DrapeEngine {
  -m_frontend : drape_ptr~FrontendRenderer~
  -m_backend : drape_ptr~BackendRenderer~
  -m_threadCommutator : drape_ptr~ThreadsCommutator~
  -m_textureManager : drape_ptr~TextureManager~
  -m_requestedTiles : drape_ptr~RequestedTiles~
  -m_viewport : Viewport
  +DrapeEngine(Params params)
  +SetModelViewCenter(PointD center, int zoom, bool anim, bool track) void
  +UpdateUserMarks(UserMarksProvider provider, bool firstTime) void
  +AddSubroute(SubrouteConstPtr subroute) DrapeID
  +SetRenderingEnabled(ref_ptr~GraphicsContextFactory~ f) void
  +Resize(int w, int h) void
}

class FrontendRenderer {
  -m_layers : array~RenderLayer~
  -m_overlayTree : drape_ptr~OverlayTree~
  -m_userEventStream : UserEventStream
  -m_requestedTiles : ref_ptr~RequestedTiles~
  -m_currentZoomLevel : int
  +AcceptMessage(ref_ptr~Message~ msg) void
  +RenderFrame() void
  +RenderScene(ScreenBase modelView, bool activeFrame) void
  +ResolveTileKeys(ScreenBase screen) TTilesCollection
  +ProcessEvents(bool modelViewChanged, bool viewportChanged) ScreenBase
  +OnTap(PointD pt, bool isLong) void
}

class BackendRenderer {
  -m_model : MapDataProvider
  -m_readManager : drape_ptr~ReadManager~
  -m_batchersPool : drape_ptr~BatchersPool~
  -m_requestedTiles : ref_ptr~RequestedTiles~
  +AcceptMessage(ref_ptr~Message~ msg) void
  +RenderFrame() void
  +FlushGeometry(TileKey key, RenderState st, drape_ptr~RenderBucket~ buf) void
  +RecacheGui(TWidgetsInitInfo info, bool reset) void
}

class ThreadsCommutator {
  -m_acceptors : map~ThreadName_Acceptor~
  +RegisterThread(ThreadName name, MessageAcceptor acceptor) void
  +PostMessage(ThreadName name, drape_ptr~Message~ msg, MessagePriority prio) void
}

class TileKey {
  +m_x : int
  +m_y : int
  +m_zoomLevel : int
  +m_generation : uint64_t
  +GetGlobalRect() RectD
}

%% ============================================================
%% SHARED OFFLINE SUBSTRATE — locally downloaded MWM map files
%% ============================================================

class DataSource {
  +GetMwmsInfo() vector~MwmInfo~
  +GetMwmIdByCountryFile(CountryFile f) MwmId
  +ReadFeatures(FeatureCallback fn, vector~FeatureID~ ids) void
  +GetMwmHandleById(MwmId id) Handle
}

%% ---- Search relationships ----
Engine "1" *-- "*" Processor : owns per-thread contexts
Engine ..> SearchParams : accepts request
Processor *-- "1" Geocoder : owns
Processor *-- "1" PreRanker : owns
Processor *-- "1" Ranker : owns
Processor *-- "1" Emitter : owns
Processor ..> SearchParams : reads query state
Geocoder ..> PreRanker : emits PreRankerResults
PreRanker ..> Ranker : forwards top-N batches
Ranker --> Emitter : hands search Results
Ranker ..> Result : builds via MakeResult
Emitter "1" o-- "*" Result : collects
Emitter ..> SearchParams : delivers via onResults

%% ---- Drape relationships ----
DrapeEngine *-- "1" FrontendRenderer : owns render thread
DrapeEngine *-- "1" BackendRenderer : owns resource thread
DrapeEngine *-- "1" ThreadsCommutator : owns message bus
FrontendRenderer --> ThreadsCommutator : posts tile requests
BackendRenderer --> ThreadsCommutator : posts flush messages
ThreadsCommutator --> FrontendRenderer : routes to RenderThread
ThreadsCommutator --> BackendRenderer : routes to ResourceThread
FrontendRenderer ..> TileKey : resolves visible tiles
BackendRenderer ..> TileKey : keys GPU geometry

%% ---- Shared dependency: both engines read the same MWM files ----
Engine --> DataSource : queries MWM features
Geocoder --> DataSource : matches name / category tries
Ranker --> DataSource : reverse-geocodes address
BackendRenderer --> DataSource : reads vector features
```

## Reading the Diagram

### (a) The search cluster — an async, four-stage pipeline

`search::Engine` is the thread-safe **facade** the rest of the app (via `Framework`) talks to. It owns a pool of worker threads (`m_threads`), each paired with a per-thread `Context` that carries a reusable `Processor`, plus a mutex-guarded message queue (`m_messages`). `Engine::Search(SearchParams)` enqueues the request and immediately returns a `weak_ptr<ProcessorHandle>` — a cooperative **cancellation token** the caller keeps to abort a stale query the instant the user types another character. An idle worker in `MainLoop` pops the message and calls `DoSearch`, which attaches the handle to a `Processor` and runs it. The composition edges (`Engine *-- Processor`) capture that the engine owns these worker contexts outright.

The **`Processor`** is the per-query orchestrator and owns the four pipeline stages by composition. It tokenizes the query, attempts special interpretations (`SearchCoordinates`, `SearchPlusCode`, postcode, feature-id) that can short-circuit, then wires and drives the normal pipeline:

- **`Geocoder`** matches query tokens against the feature-name and category tries inside each candidate MWM (running `GoEverywhere` or `GoInViewport`), emitting candidate features as `PreRankerResult`s.
- **`PreRanker`** is a cheap first pass: it dedups, applies distance thresholds, sorts by a coarse pre-rank, and forwards only the top-N `m_batchSize` batches onward — bounding how much expensive work the next stage does.
- **`Ranker`** performs full relevance ranking, resolves a display address through its `ReverseGeocoder`, scores name/locale match, and converts each survivor into a user-facing `Result` via `MakeResult`.
- **`Emitter`** collects those `Result` objects into a `Results` container and streams them to the UI through the `SearchParams` callbacks (`m_onResults`), enabling incremental result updates.

`SearchParams` is the immutable request (query, locale, viewport, optional position, mode, result-delivery callbacks) that threads from `Engine` all the way into `Emitter`, closing the loop back to the caller.

### (b) The Drape cluster — a two-thread render pipeline

`DrapeEngine` is the **facade** over rendering, owned by `Framework` as a `drape_ptr`. By composition it owns the two renderers and the message bus that couples them. **`BackendRenderer`** runs on the resource/reader thread: on tile-read messages it pulls features from its `MapDataProvider` through a `ReadManager`, batches them into GPU `RenderBucket`s via a `BatchersPool` keyed by `TileKey`, and calls `FlushGeometry` to push the result forward. **`FrontendRenderer`** runs on the render thread: `ResolveTileKeys` computes the visible tile set for the current `ScreenBase`, `ProcessEvents` drains touch/scale/rotate input from its `UserEventStream`, and the per-frame `RenderScene` loop draws the depth-ordered layers (2D, 3D, overlays, user marks, route, traffic, transit).

Neither renderer calls the other directly. All cross-thread traffic flows through **`ThreadsCommutator`**, the message bus: each renderer registers its queue under a `ThreadName`, and `PostMessage` routes tile-read requests forward and geometry-flush messages back with a priority. **`TileKey`** (x, y, zoom, and a `m_generation` counter) is the spatial/temporal key that ties the two threads together — the frontend requests tiles by key, the backend tags flushed geometry by the same key, and the `m_generation` field lets the frontend drop stale tiles after a viewport change.

### The shared dependency — one offline `DataSource`

The load-bearing insight of this diagram is the convergence at the bottom. Both engines are read-only consumers of the same **`DataSource`**, which abstracts the locally downloaded MWM (per-country/region OpenStreetMap) files. On the search side, `Geocoder` reads name/category tries and `Ranker` reverse-geocodes addresses out of it; on the render side, `BackendRenderer` reads the very same vector features to build tiles. Because every arrow into `DataSource` is a query against on-disk map files — never a network call — the same architecture that lets you search "coffee" also lets you pan the map, both fully offline. The two pipelines stay decoupled (separate threads, separate message queues, no mutual references) precisely so that a long geocoding pass and a fast render frame can read the shared map data concurrently without blocking one another.

### Relationship legend

- `*--` **composition** — the owner constructs and exclusively owns the part (`Engine`→`Processor`, `Processor`→pipeline stages, `DrapeEngine`→renderers/commutator).
- `o--` **aggregation** — `Emitter` accumulates `Result` objects it collects but that are handed off to the caller.
- `-->` **association** — a held reference or routing relationship (renderers↔`ThreadsCommutator`, both engines→`DataSource`).
- `..>` **dependency** — transient use across a call boundary (`Geocoder`→`PreRanker` result hand-off, renderers→`TileKey`, stages→`SearchParams`).