# System Dynamics 1 — Application Launch & Offline Map Rendering

This sequence traces MAPS.ME (omim) from a cold application start through `Framework` bootstrap, offline registration of downloaded per-country `.mwm` map files via the indexer `DataSource`, and into the steady-state interactive rendering loop where a user pan/zoom drives the `DrapeEngine` two-thread pipeline — `BackendRenderer` reading vector features and batching GPU geometry, `FrontendRenderer` composing depth-ordered layers and presenting frames to the GPU — with every stage operating entirely offline against local map data.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'fontSize':'14px','fontFamily':'Inter, Segoe UI, sans-serif'}}}%%
sequenceDiagram
    participant User as 📱 User / UI Shell
    participant Framework as 🧭 Framework
    participant Platform as ⚙️ Platform
    participant DataSource as 🗺️ DataSource / Index
    participant DrapeEngine as 🎨 DrapeEngine
    participant BackendRenderer as 🧵 BackendRenderer
    participant FrontendRenderer as 🖼️ FrontendRenderer
    participant GPU as 🖥️ GPU

    rect rgb(228, 240, 255)
    Note over User,GPU: Phase 1 — Initialization (cold start, fully offline)

    User->>+Framework: launch app — construct Framework()
    Framework->>+Platform: Platform::Get() load settings & storage paths
    Note over Platform: Resolves writable/data dirs, visual scale (m_vs)<br/>and UI locale from local config — no network access
    Platform-->>-Framework: writable dir, visual scale, locale

    Framework->>+DataSource: RegisterAllMaps() on FeaturesFetcher
    Note over DataSource: Scans the writable dir for downloaded per-country<br/>.mwm (MWM) map files and registers each into the MwmSet<br/>— all vector map data is on-device, zero network I/O
    DataSource-->>-Framework: FeaturesFetcher ready (registered MwmSet)

    User->>Framework: CreateDrapeEngine(contextFactory, DrapeCreationParams)
    Note over Framework,DrapeEngine: Params carry the Viewport, visual scale and a<br/>MapDataProvider bridged to the indexer FeaturesFetcher
    Framework->>+DrapeEngine: new df::DrapeEngine(Params)
    DrapeEngine->>DrapeEngine: create ThreadsCommutator, TextureManager,<br/>GlyphGenerator, RequestedTiles
    DrapeEngine->>+BackendRenderer: launch resource/upload thread — register message queue
    DrapeEngine->>+FrontendRenderer: launch render thread — register message queue
    Framework->>DrapeEngine: SetRenderingEnabled(contextFactory)
    DrapeEngine->>BackendRenderer: OnContextCreate() — InitContextDependentResources()
    DrapeEngine->>FrontendRenderer: OnContextCreate() — build shaders (ProgramManager) & framebuffers
    Note over BackendRenderer,FrontendRenderer: The two threads communicate only through the<br/>ThreadsCommutator message bus — no shared mutable state
    DrapeEngine-->>-Framework: engine ready (ref_ptr handed to Bookmark/Routing/Traffic managers)
    Framework-->>-User: map surface attached, first frame requested
    end

    rect rgb(230, 250, 234)
    Note over User,GPU: Phase 2 — Interactive rendering loop (pan / zoom, offline)

    User->>+DrapeEngine: AddTouchEvent(TouchEvent) — pan / pinch-zoom
    DrapeEngine->>FrontendRenderer: AddUserEvent(UserEvent)
    FrontendRenderer->>FrontendRenderer: ProcessEvents() via UserEventStream — new ScreenBase
    FrontendRenderer->>FrontendRenderer: ResolveZoomLevel() / ResolveTileKeys(screen) — visible TTilesCollection
    Note over FrontendRenderer: Visible tiles recorded in RequestedTiles<br/>tile granularity and geometry scale follow the zoom level
    FrontendRenderer->>BackendRenderer: PostMessage(TileReadStarted / TileRead) via ThreadsCommutator
    Note over BackendRenderer,FrontendRenderer: Cross-thread message queue is priority-ordered<br/>renderers exchange work only as Message objects
    DrapeEngine-->>-User: ModelViewChangedHandler fires back to UI

    BackendRenderer->>+DataSource: ReadManager reads features for each TileKey
    Note over DataSource: Decodes FeatureType geometry & attributes from the<br/>local .mwm tiles at the requested scale — offline only
    DataSource-->>-BackendRenderer: feature geometry & attributes

    BackendRenderer->>BackendRenderer: BatchersPool keyed by TileKey builds GPU RenderBuckets (RenderState)
    BackendRenderer->>FrontendRenderer: FlushGeometry(key, RenderState, RenderBucket) via commutator
    FrontendRenderer->>FrontendRenderer: AddToRenderGroup(state, bucket, tileKey), guarded by CheckTileGenerations()
    Note over FrontendRenderer: Stale-generation buckets are dropped<br/>once m_notFinishedTiles empties, m_firstTilesReady becomes true

    loop every frame — target ~60 FPS (throttled when idle)
        FrontendRenderer->>FrontendRenderer: RenderFrame() — RenderScene(modelView)
        FrontendRenderer->>GPU: Render2dLayer / PreRender3d / Render3dLayer (buildings framebuffer)
        FrontendRenderer->>GPU: BuildOverlayTree — RenderOverlayLayer / RenderUserMarksLayer
        FrontendRenderer->>GPU: RenderRouteLayer / RenderTrafficLayer / RenderTransitSchemeLayer
        FrontendRenderer->>+GPU: PostprocessRenderer present frame (draw calls via ProgramManager)
        GPU-->>-FrontendRenderer: frame presented (swap buffers)
        Note over FrontendRenderer: FrameData inactive-frame counter throttles idle redraws<br/>when the view is stable and no new tiles arrive
    end
    end

    Note over BackendRenderer,FrontendRenderer: Both threads persist for the app lifetime and are torn<br/>down on SetRenderingDisabled / DestroyDrapeEngine (offline throughout)
    FrontendRenderer-->>-DrapeEngine: render thread ends on Teardown()
    BackendRenderer-->>-DrapeEngine: resource thread ends on Teardown()
```