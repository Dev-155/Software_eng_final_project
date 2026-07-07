# System Dynamics 4 — Offline Map Download, Update & Registration

## Introduction

MAPS.ME renders maps, searches and routes **entirely offline**, but the vector map data itself has to reach the device somehow. This System Dynamics view documents the *one and only* online interaction in the whole application: fetching per-country/region map files (`.mwm`), keeping them current with small binary diffs, and registering them into the live engine so freshly downloaded geography starts rendering without an app restart. The user browses a hierarchical country tree whose sizes and states are served by `storage::Storage` from a bundled `countries.txt` index, taps *Download*, and a resumable, chunked HTTPS transfer pulls versioned data from a CDN. On completion the file is verified, moved into place, registered into the shared `DataSource`, and the `DrapeEngine` is invalidated to re-read tiles for the current viewport. Everything else — search, routing, rendering — never touches the network.

## Participants

- 👤 **User / UI Shell** — Android (Java) or iOS (Obj-C++/Swift) download-manager screen; talks only to `Framework`.
- 🧭 **Framework** — `map/framework.hpp`; orchestrator that owns `storage::Storage`, the `DataSource` (via `FeaturesFetcher`) and the `DrapeEngine`.
- 🗂️ **Storage** — `storage::Storage`; owns the country tree, node status, download queue, verification, diffs and registration callbacks.
- 🌐 **HttpClient / Downloader** — `HttpMapFilesDownloader` + `ChunksDownloadStrategy`; performs resumable ranged HTTPS transfers.
- ☁️ **MapDataServer / CDN** — metaserver (mirror list) + content mirrors hosting versioned `.mwm` / `.mwmdiff` files.
- 🗃️ **DataSource** — `FeaturesFetcher` / `DataSource` (an `MwmSet`); registers MWM sections and serves vector features.
- 🖼️ **DrapeEngine** — `df::DrapeEngine`; re-reads and re-renders tiles once new data is registered.

```mermaid
sequenceDiagram
    autonumber
    participant U as 👤 User / UI Shell
    participant FW as 🧭 Framework
    participant ST as 🗂️ Storage
    participant DL as 🌐 HttpClient / Downloader
    participant CDN as ☁️ MapDataServer / CDN
    participant DS as 🗃️ DataSource
    participant DE as 🖼️ DrapeEngine

    Note over U,DE: This is the ONLY online flow in MAPS.ME.<br/>Rendering, search and routing all run 100% offline against local .mwm files.

    %% ============ GROUP 1: BROWSE & SELECT ============
    rect rgb(226, 240, 255)
    Note over ST: Country hierarchy, per-node byte size and SHA1<br/>come from the bundled countries.txt index.
    U ->>+ FW: openDownloader() / browse country tree
    FW ->>+ ST: GetChildren(GetRootId())
    ST -->>- FW: vector~CountryId~ children
    FW ->>+ ST: GetNodeAttrs(countryId, NodeAttrs&)
    ST -->>- FW: NodeAttrs { m_mwmSize, m_status, m_downloadedBytes }
    FW -->>- U: render tree rows (name, MB, NodeStatus)
    Note right of U: NodeStatus: NotDownloaded / OnDisk /<br/>OnDiskOutOfDate / Downloading / Error
    U ->>+ FW: tap "Download" (countryId)
    FW ->> ST: DownloadNode(countryId)
    FW -->>- U: mark row "In queue"
    end

    %% ============ GROUP 2: DOWNLOAD ============
    rect rgb(228, 252, 235)
    ST ->> ST: DownloadCountry(id, MapFileType::Map)<br/>enqueue m_queue → NodeStatus::InQueue
    ST ->>+ DL: GetServersList() [metaserver]
    DL ->>+ CDN: HTTPS GET /servers.json (mirror list)
    CDN -->>- DL: JSON array of CDN base URLs
    DL -->>- ST: ordered mirror list
    ST ->>+ DL: DownloadMapFile(urls, temp={Country}.mwm.downloading)
    Note over DL: ChunksDownloadStrategy — writes .downloading payload +<br/>.resume chunk map — each chunk is an HTTP Range request.

    loop each chunk until file complete
        DL ->> CDN: HTTPS GET /maps/{version}/{Country}.mwm<br/>Range: bytes=start-end
        alt chunk OK
            CDN -->> DL: 206 Partial Content (chunk bytes)
            DL ->> ST: OnMapFileDownloadProgress(current, total)
            ST ->> FW: m_progressFn(countryId, progress)
            FW ->> U: update progress % + ETA
        else network drop / 5xx / timeout
            CDN -->> DL: timeout or 5xx
            DL ->> DL: reconnect, resume from .resume offset<br/>failover to next mirror
        else disk out of space
            DL ->> ST: error kFileError (no space)
            ST ->> FW: status → NodeStatus::Error
            FW ->> U: show "Not enough free space"
        end
    end
    DL -->>- ST: OnMapFileDownloadFinished(success, progress)
    end

    %% ============ GROUP 3: REGISTER & RENDER ============
    rect rgb(255, 246, 230)
    ST ->> ST: verify SHA1 + byte size vs countries.txt
    alt hash & size valid
        ST ->> ST: move temp → data/{version}/{Country}.mwm
        ST ->>+ DS: RegisterMap(LocalCountryFile)
        DS -->>- ST: { MwmId, RegResult::Success }
        ST ->>+ FW: m_didDownload(countryId, localFile)
        FW ->>+ DE: InvalidateRect(mwmBounds) / Invalidate()
        DE ->>+ DS: read vector features for visible TileKeys
        DS -->>- DE: FeatureType geometry (MWM sections)
        DE -->> U: newly downloaded region renders in place
        DE -->>- FW: frame updated
        FW -->>- U: NodeStatus::OnDisk (downloaded)
    else checksum mismatch / corrupt
        ST ->> ST: delete temp → NodeStatus::Error
        ST ->> FW: notify failure (offer retry)
        FW ->> U: show "Download failed, retry"
    end
    end

    %% ============ GROUP 4: LATER — UPDATE VIA DIFF ============
    rect rgb(244, 236, 255)
    Note over ST,CDN: A newer data version is published on the CDN.<br/>Local node flips to NodeStatus::OnDiskOutOfDate.
    FW ->> U: badge "Update available"
    U ->>+ FW: tap "Update" (countryId)
    FW ->>+ ST: DownloadNode(countryId) [diff mode]
    ST ->>+ DL: DownloadMapFile(urls, {Country}.mwmdiff)
    DL ->>+ CDN: HTTPS GET /maps/{newVer}/{Country}.mwmdiff
    CDN -->>- DL: small binary patch bytes
    DL -->>- ST: OnDiffDownloadFinished(success)
    ST ->> ST: diffs::Manager.ApplyDiff(old .mwm + .mwmdiff → new .mwm)
    Note right of ST: Diffs avoid re-downloading the full country<br/>a few MB patch replaces a multi-hundred-MB file.
    ST ->>+ DS: RegisterMap(newLocalFile) [replaces old MwmId]
    DS -->>- ST: RegResult::Success
    ST -->>- FW: m_didDownload(countryId, updatedFile)
    FW ->>+ DE: Invalidate() → re-read tiles
    DE -->>- FW: tiles refreshed with new data
    FW -->>- U: NodeStatus::OnDisk (up to date)
    end

    Note over U,DE: Data is versioned (YYMMDD) and licensed under ODbL (OpenStreetMap).<br/>Attribution and license terms travel with every downloaded region.
```

## Key invariants

1. **Single network boundary.** Only `HttpMapFilesDownloader` opens sockets. `Storage`, `DataSource`, `Framework` and `DrapeEngine` are pure-local; the moment a file is on disk and registered, all further use (render, search, route) is offline.
2. **Resumability.** The `.downloading` payload plus the `.resume` chunk map let an interrupted transfer continue from the last completed byte range and fail over across CDN mirrors, so flaky connections never restart from zero.
3. **Verify-before-register.** A file is moved into `data/<version>/` and handed to `DataSource::RegisterMap` only after its SHA1 and byte size match the `countries.txt` manifest; a mismatch deletes the temp file and sets `NodeStatus::Error`.
4. **Hot registration.** New geography becomes visible without an app restart: registration returns a fresh `MwmId`, and `Framework` invalidates the `DrapeEngine`, which re-resolves the affected `TileKey`s and re-reads features from the newly registered MWM.
5. **Diff-based updates.** Out-of-date nodes (`NodeStatus::OnDiskOutOfDate`) are refreshed by downloading and applying a small `.mwmdiff` via `diffs::Manager` instead of re-fetching the whole country, then re-registering to swap the `MwmId` in place.