# MAPS.ME (omim) — Software Engineering Analysis

Software-engineering documentation for the open-source, cross-platform **offline** maps and
navigation application **MAPS.ME**, whose engine lives in the [`mapsme/omim`](https://github.com/mapsme/omim)
repository. The engine core is written in portable C++ and orchestrated by the central `Framework`
class; Android (Java), iOS (Objective-C++/Swift) and Qt desktop shells reuse it.

All diagrams are authored in **Mermaid** and grounded in the real omim source (class and method
names such as `Framework`, `DrapeEngine`, `RoutingSession`, `IndexRouter`, `DataSource`/`MwmSet`,
`storage::Storage`, `search::Engine`, `osm::Editor`). Each diagram ships three ways:

- `*.md` — the diagram in a fenced ```mermaid block **plus** an explanation (renders on GitHub and in VS Code preview),
- `*.mmd` — the raw Mermaid source (paste into <https://mermaid.live> to edit/export),
- `*.svg` — a pre-rendered image ready to drop into a report.

## Deliverables

| # | Required deliverable | Location |
|---|----------------------|----------|
| 1 | **Requirements specification (World Machine Model)** | [WorldMachineModel/WorldMachineModel.md](WorldMachineModel/WorldMachineModel.md) |
| 2 | **Logical & physical architecture** | [LogicalAndPhysicalArchitecture/](LogicalAndPhysicalArchitecture/) |
| 3 | **Class diagrams (min 3 → 4 provided)** | [ClassDiagram/](ClassDiagram/) |
| 4 | **System dynamics diagrams (min 3 → 4 provided)** | [SystemDynamicsDiagrams/](SystemDynamicsDiagrams/) |

### 1. World Machine Model
Jackson-style requirements specification following the **World → Requirements → Specifications**
structure:
- **§1 World** — six sets of environmental assumptions (connectivity, device, geospatial data, user/mobility, positioning, regulatory/licensing).
- **§2 Requirements** — eight groups of `The system shall …` statements, each with a measurable **Success Criteria**.
- **§3 Specifications** — nine technical specifications mapping the requirements onto concrete omim mechanisms (MWM format, Drape pipeline, IndexRouter/A*, token search, chunked download, etc.).

### 2. Logical & Physical Architecture
- [LogicalArchitecture.md](LogicalAndPhysicalArchitecture/LogicalArchitecture.md) — five layers: Presentation → Application/Facade → Domain/Engines → Data-Model → Foundation/Platform.
- [PhysicalArchitecture.md](LogicalAndPhysicalArchitecture/PhysicalArchitecture.md) — offline-first deployment view: everything runs on the mobile device; the map-data CDN and OSM API are contacted only when online.

### 3. Class Diagrams
1. [1-ApplicationCore.md](ClassDiagram/1-ApplicationCore.md) — `Framework` facade and the managers/engines it owns.
2. [2-MapDataAndStorage.md](ClassDiagram/2-MapDataAndStorage.md) — `DataSource`/`MwmSet`, `FeatureType`, `Classificator`, `Storage`/`CountryTree`, `osm::Editor`.
3. [3-RoutingNavigation.md](ClassDiagram/3-RoutingNavigation.md) — `RoutingManager`, `RoutingSession`, the `IRouter` hierarchy, `Route` model.
4. [4-SearchAndRendering.md](ClassDiagram/4-SearchAndRendering.md) — the `search::Engine` and `DrapeEngine` clusters, both reading from `DataSource`.

### 4. System Dynamics Diagrams (sequence diagrams)
1. [1-AppLaunchAndMapRendering.md](SystemDynamicsDiagrams/1-AppLaunchAndMapRendering.md) — cold start, map registration, and the two-thread Drape render loop.
2. [2-RouteCalculationAndNavigation.md](SystemDynamicsDiagrams/2-RouteCalculationAndNavigation.md) — async A* route build and turn-by-turn guidance with re-routing.
3. [3-OfflineSearch.md](SystemDynamicsDiagrams/3-OfflineSearch.md) — query intake, geocoding and ranking, incremental results.
4. [4-MapDownloadAndUpdate.md](SystemDynamicsDiagrams/4-MapDownloadAndUpdate.md) — the only online flow: resumable chunked download, verification, registration, diff updates.

## Regenerating the SVGs

The `.svg` files are rendered from the `.mmd` sources with the Mermaid CLI:

```bash
npm install -g @mermaid-js/mermaid-cli
mmdc -i ClassDiagram/1-ApplicationCore.mmd -o ClassDiagram/1-ApplicationCore.svg -b white
```

## Source material

- Subject project: <https://github.com/mapsme/omim> (MAPS.ME engine, Apache-2.0)
- Map data: OpenStreetMap, licensed under the Open Database License (ODbL)
