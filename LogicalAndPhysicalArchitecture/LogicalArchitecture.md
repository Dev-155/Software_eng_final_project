# MAPS.ME — Logical Architecture

## Introduction

MAPS.ME (source tree `omim`) is an open-source, cross-platform **offline** maps and navigation application built on crowd-sourced OpenStreetMap data. Because the product must render vector maps, search, and route with **no network connection**, its engine is written once in portable C++ and shared verbatim across every platform; only thin UI shells differ per operating system (Android in Java, iOS in Swift/Objective-C++, desktop in Qt). To keep that shared engine maintainable, `omim` is organized as a strict **layered architecture**: platform UI shells talk to exactly one application-core facade (`Framework`), which owns and orchestrates a set of independent domain engines (rendering, routing, search, storage, editing); those engines read a common in-memory **data model** built from downloaded `.mwm` map files; and everything ultimately rests on a **foundation/platform-abstraction layer** that hides OS differences in file I/O, networking, location, math, and serialization. This document describes those five logical layers, the dependency direction between them (strictly top-down), and the key real classes that populate each layer.

## Layered Architecture

MAPS.ME follows a classic **strict layered / dependency-inversion-at-the-top** style. Dependencies point **downward only**: a layer may call into the layer(s) beneath it but never upward. The UI shells depend solely on the `Framework` facade and never reach directly into an engine; the engines never call the UI (they communicate results back through **delegate interfaces** and **callbacks** that `Framework` and the managers implement). This is what lets the identical C++ core be linked into three unrelated UI toolkits.

1. **Presentation / UI layer** — Per-platform native views and view-controllers. They capture touch/gesture input, own the drawing surface (GL/Metal), and render lists, place-pages and navigation chrome. They hold a single reference to `Framework` and issue commands to it; all screen updates come back via `Framework`'s model-view-changed and tap callbacks.

2. **Application / Core Facade layer** — The `map/` module. `Framework` is the central orchestrator that constructs, owns, and wires together every engine, implementing the cross-engine delegate interfaces (`SearchAPI::Delegate`, `RoutingManager::Delegate`, `PositionProvider`, …) so engines can call back without knowing about each other. Feature-scoped facades — `RoutingManager`, `BookmarkManager`, `SearchAPI` — group related use-cases and mediate between the UI-facing `Framework` and the low-level engines.

3. **Domain / Engine layer** — The independent, single-responsibility engines: **Drape** (`df::DrapeEngine`) for vector-map rendering, the **routing** engine (`routing::RoutingSession` → `AsyncRouter` → `IndexRouter`) for offline path-finding and turn-by-turn guidance, the **search** engine (`search::Engine` → `Processor` → `Geocoder`/`PreRanker`/`Ranker`) for offline geocoding, **storage** (`storage::Storage` + `CountryInfoGetter`) for per-country map download/registration, and **`osm::Editor`** for in-app OSM edits. Engines depend downward on the shared data model.

4. **Data-model layer** — The `indexer/` feature model that every engine reads. `DataSource` / `MwmSet` register and memory-map downloaded `.mwm` files and expose features; `FeatureType` is the decoded geometry+attributes of one map object; `Classificator` interprets OSM type codes; the routing **index graph** (`IndexGraph` / `WorldGraph`) is the road-network view of the same data used by A* search.

5. **Foundation / Platform layer** — The portability substrate: `Platform` (per-OS file/GUI/network abstraction), `HttpClient` (map downloads), `LocationService` (GPS/`location::GpsInfo`), and the `geometry` / `coding` / `base` primitive libraries (math, serialization, threads, cancellation). Everything above is written against these interfaces, so porting to a new OS means re-implementing only this layer.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'fontSize':'14px','fontFamily':'Helvetica, Arial, sans-serif'}}}%%
flowchart TB

  %% ===================== PRESENTATION / UI =====================
  subgraph L1["1 · Presentation / UI Layer (per-platform shells)"]
    direction LR
    AndroidUI["Android Java UI<br/>(MwmActivity, GLSurfaceView)"]
    iOSUI["iOS Swift / ObjC++ UI<br/>(MapViewController, Metal layer)"]
    QtUI["Qt Desktop UI<br/>(qt/ MainWindow, DrawWidget)"]
  end

  %% ===================== APPLICATION / FACADE =====================
  subgraph L2["2 · Application / Core Facade Layer (map/)"]
    direction LR
    Framework["Framework<br/>central orchestrator / facade"]
    RoutingManager["RoutingManager"]
    BookmarkManager["BookmarkManager"]
    SearchAPI["SearchAPI"]
  end

  %% ===================== DOMAIN / ENGINES =====================
  subgraph L3["3 · Domain / Engine Layer"]
    direction LR
    DrapeEngine["df::DrapeEngine<br/>vector-map rendering"]
    RoutingEngine["routing::RoutingSession<br/>AsyncRouter · IndexRouter"]
    SearchEngine["search::Engine<br/>Processor · Geocoder · Ranker"]
    Storage["storage::Storage<br/>+ CountryInfoGetter"]
    Editor["osm::Editor"]
  end

  %% ===================== DATA MODEL =====================
  subgraph L4["4 · Data-Model Layer (indexer/)"]
    direction LR
    DataSource["DataSource / MwmSet<br/>(FeaturesFetcher)"]
    FeatureType["FeatureType"]
    Classificator["Classificator"]
    IndexGraph["IndexGraph / WorldGraph<br/>(routing graph)"]
  end

  %% ===================== FOUNDATION / PLATFORM =====================
  subgraph L5["5 · Foundation / Platform Layer"]
    direction LR
    Platform["Platform<br/>(file / GUI / net abstraction)"]
    HttpClient["HttpClient"]
    LocationService["LocationService<br/>(location::GpsInfo)"]
    Geometry["geometry<br/>(m2, mercator)"]
    Coding["coding<br/>(serialization)"]
    Base["base<br/>(threads, Cancellable)"]
  end

  %% ---------- UI -> Facade (shells talk ONLY to Framework) ----------
  AndroidUI --> Framework
  iOSUI --> Framework
  QtUI --> Framework

  %% ---------- Framework owns the feature facades ----------
  Framework --> RoutingManager
  Framework --> BookmarkManager
  Framework --> SearchAPI

  %% ---------- Facade -> Engines ----------
  Framework --> DrapeEngine
  Framework --> Storage
  Framework --> Editor
  RoutingManager --> RoutingEngine
  RoutingManager --> DrapeEngine
  BookmarkManager --> DrapeEngine
  SearchAPI --> SearchEngine

  %% ---------- Engines -> Data model ----------
  DrapeEngine --> DataSource
  RoutingEngine --> IndexGraph
  RoutingEngine --> DataSource
  SearchEngine --> DataSource
  SearchEngine --> Classificator
  Storage --> DataSource
  Editor --> DataSource
  Editor --> FeatureType

  %% ---------- Data-model internal dependencies ----------
  DataSource --> FeatureType
  FeatureType --> Classificator
  IndexGraph --> DataSource

  %% ---------- Data model / Engines -> Foundation ----------
  DataSource --> Platform
  DataSource --> Coding
  FeatureType --> Geometry
  FeatureType --> Coding
  Storage --> HttpClient
  Storage --> Platform
  RoutingEngine --> Base
  RoutingEngine --> Geometry
  SearchEngine --> Base
  DrapeEngine --> Base
  Framework --> LocationService
  Classificator --> Platform

  %% ---------- Foundation internal ----------
  HttpClient --> Platform
  LocationService --> Platform

  %% ---------- Styling ----------
  classDef ui fill:#e8f0fe,stroke:#4285f4,color:#0b2545;
  classDef facade fill:#e6f4ea,stroke:#34a853,color:#0b2545;
  classDef engine fill:#fef7e0,stroke:#f9ab00,color:#3a2f00;
  classDef data fill:#fce8e6,stroke:#ea4335,color:#3a0b00;
  classDef found fill:#f3e8fd,stroke:#a142f4,color:#2a0845;

  class AndroidUI,iOSUI,QtUI ui;
  class Framework,RoutingManager,BookmarkManager,SearchAPI facade;
  class DrapeEngine,RoutingEngine,SearchEngine,Storage,Editor engine;
  class DataSource,FeatureType,Classificator,IndexGraph data;
  class Platform,HttpClient,LocationService,Geometry,Coding,Base found;
```

## Layer Responsibilities and Key Classes

| Layer | Responsibility | Key classes (real `omim` names) |
|-------|----------------|----------------------------------|
| **1 · Presentation / UI** | Native per-OS view shells: own the GL/Metal drawing surface, translate user gestures into `Framework` calls, render place-pages, search results, and navigation chrome. Depend on `Framework` only; receive updates via model-view-changed / tap callbacks. | Android `MwmActivity` + `GLSurfaceView` (Java); iOS `MapViewController` + Metal layer (Swift / ObjC++); `qt/` `MainWindow` / `DrawWidget` (Qt desktop) |
| **2 · Application / Core Facade** | Single entry point for the UI. `Framework` constructs, owns, and wires every engine, implements cross-engine delegate interfaces, and exposes one API surface. Feature facades group related use-cases and bridge engines to renderer/marks. | `Framework`, `RoutingManager`, `BookmarkManager`, `SearchAPI`, `place_page::Info` |
| **3 · Domain / Engine** | Independent, single-purpose engines, each running its own threads/pipeline and reporting back through callbacks. Rendering, offline routing, offline geocoding, per-country map download/registration, and OSM editing. | `df::DrapeEngine` (with `FrontendRenderer`/`BackendRenderer`/`ThreadsCommutator`); `routing::RoutingSession` → `AsyncRouter` → `IndexRouter` (with `IRouter`, `AStarAlgorithm`); `search::Engine` → `Processor` → `Geocoder`/`PreRanker`/`Ranker`/`Emitter`; `storage::Storage` + `CountryInfoGetter`; `osm::Editor` |
| **4 · Data-Model** | Shared in-memory model derived from downloaded `.mwm` files. Registers/memory-maps map files, decodes features, interprets OSM type codes, and exposes the road network for routing. Read by every engine; written by `Storage` (registration) and `Editor` (edits). | `DataSource` / `MwmSet` (via `FeaturesFetcher`), `FeatureType`, `Classificator`, `IndexGraph` / `WorldGraph`, `IndexGraphStarter` |
| **5 · Foundation / Platform** | Portability substrate hiding all OS differences: file/GUI/network abstraction, HTTP for map downloads, GPS/location feed, plus math, serialization, threading and cooperative cancellation primitives. Re-implemented per OS; nothing above depends on OS APIs directly. | `Platform`, `HttpClient`, `LocationService` (`location::GpsInfo`), `geometry` (`m2::PointD`/`RectD`, mercator), `coding` (readers/writers), `base` (threads, `base::Cancellable`) |

**Dependency rule.** Arrows in the diagram flow strictly top-to-bottom: UI → `Framework` → managers → engines → data model → foundation. No engine calls the UI directly; instead, results propagate **upward** through delegate interfaces implemented by `Framework`/managers (e.g. `RoutingManager::Delegate`, `SearchAPI::Delegate`, `ReadyCallbackOwnership`, `ModelViewChangedHandler`) and through incremental callbacks (`SearchParams::m_onResults`, `ChangeSessionStateCallback`). This inversion at the boundaries — commands down, events up — is what keeps the single shared C++ core independent of the three platform UI shells.