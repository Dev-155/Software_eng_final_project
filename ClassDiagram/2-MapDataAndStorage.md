# Class Diagram 2 — Map Data Model, Storage & Offline Editing

## Introduction

Everything MAPS.ME renders, searches, routes over and lets the user edit ultimately resolves to a single physical artifact: the **MWM file** — a per-country/region binary that packs the OpenStreetMap-derived vector features, their spatial index, and metadata, produced offline by the generator and downloaded onto the device. This diagram documents the layer that turns those files into a queryable *map data model*. At the bottom sits the read path: `MwmSet` manages the pool of registered MWM files and hands out RAII `MwmHandle`s that lock a decoded `MwmValue`; `DataSource` (historically called the *Index*) derives from `MwmSet` and adds the spatial-query API (`ForEachInRect`, feature reading) that yields `FeatureType` objects, whose numeric type ids are interpreted against the shared `Classificator` tree. Above the read path sits the *life-cycle* management: `storage::Storage` owns a `CountryTree` of downloadable `Country` nodes and drives the per-region download → apply → register state machine (surfaced through `NodeStatus`), while `CountryInfoGetter` answers "which region owns this point?" so the app knows what to offer for download. Finally, `osm::Editor` overlays *user* changes on top of the immutable MWM data — it holds a container of per-feature edit records (`FeatureTypeInfo`, each wrapping an `EditableMapObject` and a `FeatureStatus`), and it consults the underlying `DataSource` for the original feature when computing diffs to upload back to OSM. The central `Framework` owns the read path (via `FeaturesFetcher`), owns `Storage`, and forwards editing calls into the `Editor` singleton, so this diagram is the data-and-persistence backbone that all the engine subsystems (search, routing, rendering) read through.

## Class Diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "13px", "fontFamily": "Segoe UI, Helvetica, Arial, sans-serif"}}}%%
classDiagram
    direction LR

    %% ============ Orchestration ============
    class Framework {
        -m_featuresFetcher : FeaturesFetcher
        -m_storage : Storage
        -m_infoGetter : CountryInfoGetter
        +RegisterAllMaps() void
        +DeregisterAllMaps() void
        +GetStorage() Storage
        +GetDataSource() DataSource
        +GetCountryIndex(PointD pt) CountryId
        +SaveEditedMapObject(EditableMapObject emo) SaveResult
        +CreateMapObject(PointD pt, uint32 type, EditableMapObject out) bool
    }

    class FeaturesFetcher {
        -m_dataSource : FrozenDataSource
        -m_rect : RectD
        +GetDataSource() DataSource
        +RegisterMap(LocalCountryFile localFile) RegResult
        +DeregisterMap(CountryFile country) void
        +ClearCaches() void
    }

    %% ============ Data source / MWM pool ============
    class MwmSet {
        <<abstract>>
        -m_info : MwmInfoTable
        -m_cache : ValueCache
        +Register(LocalCountryFile localFile) RegResult
        +Deregister(CountryFile country) bool
        +GetMwmHandleById(MwmId id) MwmHandle
        +GetMwmHandleByCountryFile(CountryFile cf) MwmHandle
        +GetMwmIdByCountryFile(CountryFile cf) MwmId
        +GetMwmsInfo(MwmInfoList out) void
        #CreateValue(MwmInfo info) MwmValuePtr
        #ClearCache() void
    }

    class DataSource {
        <<abstract>>
        +RegisterMap(LocalCountryFile localFile) RegResult
        +DeregisterMap(CountryFile country) bool
        +ForEachInRect(FeatureCallback fn, RectD rect, int scale) void
        +ForEachInScale(FeatureCallback fn, int scale) void
        +ForEachFeatureIDInRect(FeatureIdCallback fn, RectD rect, int scale) void
        +ReadFeatures(FeatureCallback fn, FeatureIdList ids) void
        #CreateValue(MwmInfo info) MwmValuePtr
    }

    class MwmHandle {
        -m_mwmSet : MwmSet
        -m_mwmId : MwmId
        -m_value : MwmValuePtr
        +GetValue() MwmValue
        +IsAlive() bool
        +GetId() MwmId
        +GetInfo() MwmInfo
    }

    class MwmValue {
        +m_cont : FilesContainerR
        +m_factory : IndexFactory
        +m_metaDeserializer : MetadataDeserializer
        +GetHeader() DataHeader
        +GetMwmVersion() MwmVersion
        +GetRegionData() RegionData
        +GetCountryFileName() string
    }

    class MwmId {
        -m_info : MwmInfoPtr
        +GetInfo() MwmInfoPtr
        +IsAlive() bool
        +IsDeregistered() bool
        +GetName() string
    }

    %% ============ Feature model ============
    class FeatureType {
        -m_id : FeatureID
        -m_limitRect : RectD
        -m_types : Types
        +GetID() FeatureID
        +GetGeomType() GeomType
        +GetTypesCount() size_t
        +ForEachType(TypeVisitor fn) void
        +GetLimitRect(int scale) RectD
        +GetCenter() PointD
        +GetReadableName() string
        +ParseGeometry(int scale) void
        +ParseMetadata() void
        +GetMetadata() Metadata
    }

    class Classificator {
        <<singleton>>
        -m_root : ClassifObject
        -m_mapping : IndexAndTypeMapping
        +GetTypeByPath(StringList path) uint32
        +GetTypeByReadableObjectName(string name) uint32
        +GetFullObjectName(uint32 type) string
        +GetReadableObjectName(uint32 type) string
        +GetRoot() ClassifObject
        +ReadClassificator(Reader r) void
    }

    %% ============ Storage / download life cycle ============
    class Storage {
        -m_countries : CountryTree
        -m_queue : Queue
        -m_localFiles : LocalFilesMap
        -m_downloader : MapFilesDownloader
        -m_currentVersion : int64
        +RegisterAllLocalMaps(bool enableDiffs) void
        +DownloadNode(CountryId countryId) void
        +DeleteNode(CountryId countryId) void
        +GetNodeStatus(CountryId countryId, NodeStatuses out) void
        +GetNodeAttrs(CountryId countryId, NodeAttrs out) void
        +CountryStatusEx(CountryId countryId) Status
        +RetryDownloadNode(CountryId countryId) void
        +CancelDownloadNode(CountryId countryId) void
        +GetChildren(CountryId parent, CountriesVec out) void
        +GetRootId() CountryId
        +Subscribe(ChangeCountryFunction onChange, ProgressFunction onProgress) int
    }

    class Country {
        -m_name : CountryId
        -m_parent : CountryId
        -m_file : CountryFile
        -m_subtreeMwmNumber : MwmCounter
        -m_subtreeMwmSize : MwmSize
        +GetFile() CountryFile
        +GetSubtreeMwmCounter() MwmCounter
        +GetSubtreeMwmSizeBytes() MwmSize
        +Name() CountryId
    }

    class CountryTree {
        -m_countryTree : CountryNode
        -m_countryTreeMap : NameToNodeMap
        +Find(CountryId key) CountryNode
        +FindFirst(CountryId key) CountryNode
        +GetRoot() CountryNode
        +AddAtDepth(int level, Country value) CountryNode
        +Clear() void
    }

    class CountryInfoGetter {
        -m_countries : CountryDefVec
        -m_countryIndex : RegionsMap
        +GetRegionCountryId(PointD pt) CountryId
        +GetRegionsCountryId(PointD pt, CountriesVec out) void
        +GetLimitRectForLeaf(CountryId leaf) RectD
        +RegionIdByName(string name) CountryId
    }

    %% ============ Offline editing ============
    class Editor {
        <<singleton>>
        -m_features : FeaturesContainer
        -m_delegate : DelegatePtr
        -m_storage : EditsStoragePtr
        -m_notes : NotesPtr
        +Instance() Editor
        +LoadEdits() void
        +Save() bool
        +GetFeatureStatus(MwmId mwmId, uint32 index) FeatureStatus
        +GetEditedFeature(FeatureID fid, FeatureType out) bool
        +GetEditableProperties(FeatureType ft) EditableProperties
        +SaveEditedMapObject(EditableMapObject emo) SaveResult
        +DeleteFeature(FeatureID fid) void
        +CreateMapObject(FeatureID fid, uint32 type, EditableMapObject out) bool
        +ForEachCreatedFeature(MwmId mwmId, FeatureIdFn fn) void
        +UploadChanges(string key, string secret, KeyValueTags tags) void
    }

    class FeatureTypeInfo {
        -m_status : FeatureStatus
        -m_object : EditableMapObject
        -m_uploadStatus : string
        -m_uploadAttemptTimestamp : Timestamp
        -m_modificationTimestamp : Timestamp
        +GetStatus() FeatureStatus
    }

    class EditableMapObject {
        -m_mercator : PointD
        -m_name : StringUtf8Multilang
        -m_houseNumber : string
        -m_types : FeatureTypes
        -m_metadata : Metadata
        -m_editableProperties : EditableProperties
        +GetID() FeatureID
        +SetName(string name, int8 lang) void
        +SetHouseNumber(string house) void
        +SetTypes(FeatureTypes types) void
        +GetMetadata() Metadata
        +IsValid() bool
    }

    %% ============ Enumerations ============
    class NodeStatus {
        <<enumeration>>
        Undefined
        Downloading
        Applying
        InQueue
        Error
        OnDisk
        OnDiskOutOfDate
        NotDownloaded
        Partly
    }

    class FeatureStatus {
        <<enumeration>>
        Untouched
        Deleted
        Obsolete
        Modified
        Created
    }

    %% ============ Relationships ============
    %% -- Orchestration --
    Framework *-- FeaturesFetcher : owns
    Framework --> Storage : owns and drives downloads
    Framework --> CountryInfoGetter : owns
    Framework ..> Editor : SaveEditedMapObject / CreateMapObject
    Framework ..> EditableMapObject : builds and fills

    %% -- Read path --
    FeaturesFetcher *-- DataSource : m_dataSource
    DataSource --|> MwmSet : is a
    MwmSet "1" *-- "*" MwmValue : caches decoded
    MwmSet "1" o-- "*" MwmId : indexes
    MwmSet ..> MwmHandle : creates on lock
    MwmHandle --> MwmValue : locks
    MwmHandle --> MwmId : identifies
    DataSource ..> FeatureType : reads
    FeatureType ..> Classificator : resolves type ids

    %% -- Storage / download --
    Storage "1" *-- "1" CountryTree : m_countries
    CountryTree "1" *-- "*" Country : tree nodes
    Storage --> Country : downloads and registers
    Storage ..> NodeStatus : reports
    Storage ..> FeaturesFetcher : registered MWM loaded via
    CountryInfoGetter ..> Country : maps point to region

    %% -- Editing --
    Editor "1" *-- "*" FeatureTypeInfo : m_features
    FeatureTypeInfo *-- EditableMapObject : holds
    FeatureTypeInfo --> FeatureStatus : tagged
    Editor --> DataSource : reads original feature
    Editor ..> FeatureStatus : GetFeatureStatus
    Editor ..> EditableMapObject : consumes / produces
```

## Explanation

### The read path — `MwmSet`, `DataSource`, handles and values

`MwmSet` (indexer/mwm_set.hpp) is the abstract base that owns the *pool* of registered map files. `Register(LocalCountryFile)` adds a physical MWM (returning a `RegResult` pair of `MwmId` + registration outcome), and `Deregister(CountryFile)` removes it. Callers never touch a raw file — they call `GetMwmHandleById(MwmId)` (the canonical accessor named in the brief) to obtain an `MwmHandle`. The **`MwmHandle` is an RAII lock**: while it is alive it pins a decoded `MwmValue` in the set's cache so background threads cannot deregister the file mid-read; when it is destroyed the value may be evicted. `MwmValue` is the decoded file — a `FilesContainerR` over the MWM sections plus an `IndexFactory`, the feature-offsets table and metadata deserializer — and exposes `GetHeader()`, `GetMwmVersion()` and `GetRegionData()`. This is why the diagram shows `MwmSet "1" *-- "*" MwmValue` as **composition** (the set owns and caches the decoded values) and `MwmHandle --> MwmValue` as an association (the handle merely locks one). An `MwmId` is a lightweight wrapper around a shared `MwmInfo` record (region bounds `RectD`, scale range, and registration status), which is why it is drawn as an aggregation (`o--`) off `MwmSet`: ids outlive individual handles and are copyable value keys.

`DataSource` (indexer/data_source.hpp) — the class older docs call the **Index** — realizes `MwmSet` (`DataSource --|> MwmSet`, a real C++ inheritance) and adds the geographic query surface: `RegisterMap`/`DeregisterMap` wrap the base register calls, while `ForEachInRect`, `ForEachInScale` and `ForEachFeatureIDInRect` walk the per-MWM spatial index and materialize `FeatureType` objects (`DataSource ..> FeatureType`). `FeaturesFetcher` (map/features_fetcher.hpp) is the thin owner Framework actually holds — it embeds a `FrozenDataSource` (`FeaturesFetcher *-- DataSource`) and exposes `GetDataSource()` to every engine that needs to read the map.

### Features and classification

A `FeatureType` (indexer/feature.hpp) is one geographic object decoded lazily from an `MwmValue`: `ParseGeometry(scale)` and `ParseMetadata()` decode only what a caller needs. Its identity is a `FeatureID` (an `{MwmId, index}` pair, returned by `GetID()`), and its semantic classification is a set of numeric type ids obtained through `ForEachType`/`GetTypesCount`. Those ids are meaningless without the **`Classificator`** (indexer/classificator.hpp), the process-wide singleton (accessed via `classif()`) that holds the `ClassifObject` type tree loaded from `classificator.txt`. `GetTypeByPath({"amenity","cafe"})` maps a path to a `uint32` type, and `GetReadableObjectName(type)` maps back — so `FeatureType ..> Classificator` captures the dependency every renderer, search and edit path relies on to interpret a feature's type.

### Storage and the download life cycle

`storage::Storage` (storage/storage.hpp) manages *which* MWMs exist on disk and drives downloading. Its `CountryTree m_countries` (composition) is built from `countries.txt` and mirrors the download UI hierarchy (World → continents → countries → sub-regions); each node carries a `Country` value with a `CountryFile` and subtree aggregates (`GetSubtreeMwmCounter`, `GetSubtreeMwmSizeBytes`) used to show group sizes. `RegisterAllLocalMaps(enableDiffs)` scans the data directory and registers already-present files; `DownloadNode(CountryId)` enqueues a region (or a whole subtree) onto `m_queue` and hands it to the `MapFilesDownloader`, and `DeleteNode(CountryId)` removes it — the exact method names the brief calls out. Progress and completion are surfaced to observers via `Subscribe(...)` and queried with `GetNodeStatus`/`GetNodeAttrs`.

The **download lifecycle statuses** are modeled by the `NodeStatus` enumeration: a node moves `NotDownloaded → InQueue → Downloading → Applying → OnDisk`, can regress to `OnDiskOutOfDate` when a newer map version ships, drops to `Error` on failure (then `RetryDownloadNode`/`CancelDownloadNode`), and reports `Partly` for a group whose children are in mixed states. (The older leaf-level `Status` enum — `EOnDisk`, `EOnDiskOutOfDate`, `ENotDownloaded`, `EDownloadFailed`, `EDownloading`, `EInQueue`, `EMixed` — returned by `CountryStatusEx` maps onto the same lifecycle.) Once a file finishes applying, Storage's change callback drives `Framework` to register it into the read path, which is why the diagram draws `Storage ..> FeaturesFetcher`. `CountryInfoGetter` (storage/country_info_getter.hpp) is the reverse-lookup companion Framework owns separately: `GetRegionCountryId(PointD)` answers which `Country`/region a screen point or GPS position belongs to, so the app can prompt to download the right map or resolve a routing "need more maps" result.

### Offline editing — `osm::Editor` and user feature-edits

`osm::Editor` (editor/osm_editor.hpp) is the singleton (`Editor::Instance()`) that overlays user changes on top of the immutable MWM data without ever rewriting the MWM files. It holds `m_features : FeaturesContainer` — conceptually a `map<MwmId, map<uint32 index, FeatureTypeInfo>>` — which is the **"user FeatureEdits"** store the brief asks for; the diagram models each record as a `FeatureTypeInfo` composed into the Editor (`Editor "1" *-- "*" FeatureTypeInfo`). Each `FeatureTypeInfo` pairs an edited `EditableMapObject` with a `FeatureStatus` and upload bookkeeping (upload status and modification timestamps).

`GetFeatureStatus(MwmId, index)` (the method named in the brief) returns the `FeatureStatus` enum — `Untouched`, `Modified`, `Created`, `Deleted` or `Obsolete` — telling renderer, search and routing whether to prefer the edited version of a feature over the on-disk one. The editing flow is: Framework builds an `EditableMapObject` (via `CreateMapObject` for a brand-new POI, or by loading an existing feature), the UI fills it through setters (`SetName`, `SetHouseNumber`, `SetTypes`, metadata), and `Framework::SaveEditedMapObject` forwards it to `Editor::SaveEditedMapObject`, which diffs it and records a `FeatureTypeInfo` with the appropriate status (`Modified`/`Created`). To compute that diff and to serve `GetEditedFeature`, the Editor must read the *original* feature, so it reaches into the `DataSource` (through its `Delegate`) — captured by `Editor --> DataSource`, the association the brief requests. `Save()`/`LoadEdits()` persist the pending edits to a local XML store, and `UploadChanges(...)` later pushes accumulated changes back to the OpenStreetMap API. `Framework` sits atop all of this: it composes `FeaturesFetcher`, owns `Storage` and `CountryInfoGetter`, and delegates edits into the `Editor` singleton, making it the single façade through which the platform UI shells reach the entire map-data, storage and editing layer.