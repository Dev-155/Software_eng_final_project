# MAPS.ME — Physical (Deployment) Architecture

## Introduction

MAPS.ME (the open-source *omim* engine) is an **offline-first** mobile mapping and navigation application: a traveller standing in a foreign city with no SIM, an airplane-mode hiker, or a driver in a tunnel must still be able to render the map, search for a café, and be routed turn-by-turn — all with **zero connectivity**. Consequently the physical view is dominated by a single, self-sufficient node: the **user's mobile device**. Every core capability (vector rendering, offline geocoding, offline car/pedestrian/bicycle/transit routing, bookmarks, and OSM editing) is served entirely from artifacts that live on the device's own filesystem — downloaded per-country `.mwm` map files, `bookmarks.kml`, `settings.ini`, and pending `edits.xml`. Backend and edge infrastructure exists only to **seed and refresh** those artifacts: a versioned map-data CDN delivers `.mwm` files, the OpenStreetMap API absorbs the user's edits when they eventually reconnect, and a small set of clearly optional online services (traffic, transit, search-partner metadata, ads) enrich — but never gate — the experience. The deployment diagram below therefore draws the device as a fully closed system with only **intermittent, dashed** links reaching out to the network.

## Deployment Diagram

```mermaid
graph LR
  %% ============================================================
  %% USER DEVICE — self-sufficient, works fully offline
  %% ============================================================
  subgraph DEVICE["«device» Mobile Device — Android / iOS (offline-first)"]
    direction TB

    subgraph PROC["«executionEnvironment» OS Process: MAPS.ME app"]
      direction TB
      UI["«component» UI Shell<br/>Android Java • iOS Obj-C++ / Swift<br/>talks ONLY to Framework"]

      subgraph ENGINE["«artifact» Native C++ Engine (libmapswithme .so / .a)"]
        direction TB
        FW["Framework (map/)<br/>central orchestrator"]
        DRAPE["df::DrapeEngine<br/>vector renderer"]
        ROUTE["routing::RoutingSession<br/>+ IndexRouter (A*)"]
        SEARCH["search::Engine<br/>offline geocoder"]
        STOR["storage::Storage<br/>+ CountryInfoGetter"]
        EDIT["osm::Editor"]
        BM["BookmarkManager"]
      end
    end

    subgraph LOCAL["«artifact» Local Storage (device filesystem)"]
      direction TB
      MWM[("Downloaded *.mwm<br/>versioned country / region maps<br/>vector + search + routing sections")]
      KML[("bookmarks *.kml<br/>+ tracks")]
      EDITS[("edits.xml<br/>pending OSM changes")]
      CFG[("settings.ini<br/>+ countries.txt index")]
    end

    GPU["«device» GPU<br/>OpenGL ES / Metal"]
    GNSS["«device» GNSS Sensor<br/>GPS / GLONASS / Galileo"]
  end

  %% ============================================================
  %% ONLINE-ONLY BACKEND / EDGE — contacted intermittently
  %% ============================================================
  subgraph CLOUD["ONLINE-ONLY Backend / Edge (intermittent, non-essential)"]
    direction TB
    CDN["«server» Map Data Server / CDN<br/>hosts versioned *.mwm + countries.txt"]
    OSM["«server» OpenStreetMap API 0.6<br/>api.openstreetmap.org"]
    OPT["«server» OPTIONAL Services<br/>traffic • transit • search-partner • metadata / ads"]
  end

  %% ---------- intra-process wiring (in-memory calls) ----------
  UI -->|"Framework API calls"| FW
  FW -->|owns| DRAPE
  FW -->|owns| ROUTE
  FW -->|owns| SEARCH
  FW -->|owns| STOR
  FW -->|owns| EDIT
  FW -->|owns| BM

  %% ---------- device buses / sensors (always available) ----------
  DRAPE -->|"draws frames<br/>GL / Metal"| GPU
  GNSS -->|"GNSS signal → location::GpsInfo<br/>lat / lon / speed / bearing"| FW

  %% ---------- local file I/O (100% offline) ----------
  STOR -->|"register / read"| MWM
  DRAPE -->|"read vector features"| MWM
  SEARCH -->|"read name & category tries"| MWM
  ROUTE -->|"read routing graph"| MWM
  BM -->|"load / save KML"| KML
  EDIT -->|"persist local edits"| EDITS
  FW -->|"read / write config"| CFG

  %% ---------- network edges (dashed = online only) ----------
  CDN -. "HTTPS chunked / resumable GET<br/>*.mwm + countries.txt" .-> STOR
  EDIT -. "HTTPS + OAuth<br/>OSM changeset upload (XML)" .-> OSM
  OPT  -. "HTTPS / JSON (optional)" .-> FW

  classDef online stroke-dasharray:6 4,stroke-width:1px;
  class CDN,OSM,OPT online;
```

## Node → Hosted Artifacts / Components → Communication

| Physical Node | Stereotype | Hosted Artifacts / Components | Communication (protocol & direction) | Connectivity |
|---|---|---|---|---|
| **Mobile Device** | `«device»` | The whole app process; GPU and GNSS sensor buses | Internal system calls; renders to display, samples satellites | Always on-device |
| ↳ UI Shell | `«component»` | Android Java views / iOS Obj-C++ & Swift view controllers | In-process calls **only** to `Framework` (single API surface) | Offline |
| ↳ Native C++ Engine (`libmapswithme`) | `«artifact»` (`.so` / `.a`) | `Framework`, `df::DrapeEngine`, `routing::RoutingSession`+`IndexRouter`, `search::Engine`, `storage::Storage`+`CountryInfoGetter`, `osm::Editor`, `BookmarkManager` | In-memory method calls between managers; issues file I/O against Local Storage; drives GPU | Offline |
| ↳ Local Storage — `*.mwm` | `«artifact»` | Versioned per-country/region map files (single MWM container holding the vector-geometry, search index/tries, and routing-graph sections) | Read by DrapeEngine (features), SearchEngine (tries), RoutingSession (graph), StorageEngine (registration); written by downloader | Offline (read); written on download |
| ↳ Local Storage — `bookmarks*.kml` | `«artifact»` | User bookmark categories and GPS tracks | Async load/save by `BookmarkManager` (KML parse/serialize) | Offline |
| ↳ Local Storage — `edits.xml` | `«artifact»` | Queue of created/modified/deleted OSM objects made in-app | Written/read by `osm::Editor`; drained on upload | Offline (edit); online (upload) |
| ↳ Local Storage — `settings.ini` / `countries.txt` | `«artifact»` | App preferences and the country catalogue/index (file sizes, hashes, hierarchy) that drives download UI | Read/written by `Framework` & `Storage` | Offline |
| ↳ GPU | `«device»` | OpenGL ES (Android) / Metal (iOS) context | `DrapeEngine` submits draw calls each frame | Offline |
| ↳ GNSS Sensor | `«device»` | GPS / GLONASS / Galileo receiver | Raw satellite signal → platform location API → `location::GpsInfo` → `Framework`/`RoutingSession` | Offline (no data network needed) |
| **Map Data Server / CDN** | `«server»` | Hosted versioned `.mwm` country files + `countries.txt` master index | **HTTPS** chunked, resumable GET (range requests) into `storage::Storage` | **Online only** — needed once, to acquire/update maps |
| **OpenStreetMap API** | `«server»` | `api.openstreetmap.org` (OSM API v0.6) | **HTTPS** changeset upload of `edits.xml` (XML create/modify/delete) authenticated via **OAuth**; upload from `osm::Editor` | **Online only** — deferred sync of edits |
| **Optional Services** | `«server»` | Live traffic/transit feeds, search-partner metadata, ads/metadata endpoints | **HTTPS / JSON**, best-effort enrichment into `Framework` managers | **Online only, non-essential** — silently skipped when offline |

## Deployment Characteristics & Offline-First Guarantee

- **The device is a complete system.** The solid edges in the diagram — UI → `Framework` → engines → local `.mwm`/`.kml`/`edits.xml`, plus GPU draw and GNSS positioning — form a closed loop that requires **no network at all**. Rendering, offline search/geocoding, offline multi-modal routing (car/pedestrian/bicycle/transit over the graph baked into each `.mwm`), bookmarks, and creating OSM edits are all served from artifacts already on disk.
- **Every network link is dashed and intermittent.** The three online nodes are contacted only opportunistically: the **CDN** to download or refresh versioned `.mwm` files (chunked/resumable HTTPS so partial downloads survive a dropped connection), the **OSM API** to flush queued `edits.xml` once the user reconnects, and **optional services** for live enrichment. If any of these are unreachable, the app degrades gracefully — maps that are already downloaded keep working, and edits simply stay queued locally in `edits.xml` until the next successful upload.
- **GNSS is not a network.** Location fixes come from the on-device GNSS sensor as raw satellite signals; positioning and turn-by-turn navigation therefore continue to function with the radio in airplane mode.
- **Versioning is physical.** `.mwm` files are stored in version-stamped locations and reconciled against the downloaded `countries.txt` index, so the CDN's role is purely to seed and update these self-contained artifacts — never to serve tiles or routes at runtime.

**Bottom line:** the physical architecture deliberately pushes 100% of core functionality onto the user device. The backend/CDN/OSM/optional tier is a convenience layer for *acquiring maps* and *syncing edits*, not a runtime dependency — MAPS.ME is fully operational with zero connectivity.