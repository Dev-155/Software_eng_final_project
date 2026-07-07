# System Dynamics 3 — Offline Search & Geocoding

This sequence models a single **offline** search request in MAPS.ME (omim), from the moment a user types a query into the UI shell until a tapped result opens its place page. The entire pipeline runs against **locally downloaded MWM (Map With Metadata) files** — no network is ever contacted. `Framework` (map/framework.hpp) forwards the request to the asynchronous `search::Engine` facade, which dispatches the work onto a worker thread and returns a `weak_ptr<ProcessorHandle>` cancellation token so the UI can supersede stale queries. On the worker thread a `Processor` tokenizes and normalizes the text, drives the `Geocoder` (which matches tokens against per-MWM name/category inverted-index tries inside the viewport/locality via the `DataSource`), then feeds candidate features through the `Ranker`, which scores relevance/distance/rank, reverse-geocodes a display address, and streams user-facing `search::Result` batches back to the UI incrementally through the `Emitter`. A final tap resolves the selected result into a place page.

```mermaid
sequenceDiagram
    autonumber
    participant U as 🧑 User / UI Shell
    participant FW as 🧭 Framework
    participant ENG as 🔍 SearchEngine (search::Engine)
    participant PR as ⚙️ Processor
    participant GEO as 🗺️ Geocoder
    participant RK as 🏅 Ranker
    participant DS as 💾 DataSource (MWM tries)

    Note over U,DS: Fully OFFLINE — every match runs against locally downloaded MWM files. No network I/O.

    %% ============================================================
    %% Query intake: UI -> Framework -> Engine (async dispatch)
    %% ============================================================
    rect rgb(228, 240, 255)
        Note over U,ENG: Query intake — async dispatch & stale-query cancellation
        U ->>+ FW: type "cafe berlin" (each keystroke)
        FW ->>+ ENG: Search(SearchParams)<br/>query + viewport (m2::RectD) + position + inputLocale + mode
        Note right of ENG: If a prior query is still running,<br/>the previous ProcessorHandle::Cancel() flips<br/>base::Cancellable so the stale search bails<br/>cooperatively (IsCancelled / BailIfCancelled).
        ENG ->> ENG: PostMessage(params, handle)<br/>enqueue on m_messages under m_mu, notify m_cv
        ENG -->>- FW: weak_ptr{ProcessorHandle}
        FW -->>- U: return handle (UI retains it to cancel next keystroke)

        Note over ENG,PR: A free worker thread in MainLoop(Context) wakes on m_cv,<br/>pops the Message, and binds its per-thread Processor.
        ENG ->>+ PR: DoSearch(params, handle, processor)<br/>Attach(handle) then Processor::Search(params)
        PR ->> PR: SetInputLocale / SetPreferredLocale / SetViewport
        PR ->> PR: SetQuery -> tokenize into m_tokens + trailing m_prefix,<br/>normalize, detect categorial request
        Note right of PR: Special interpretations tried first —<br/>SearchCoordinates / SearchPlusCode /<br/>SearchPostcode / SearchByFeatureId —<br/>may short-circuit before geocoding.
    end

    %% ============================================================
    %% Geocoding: token matching against inverted-index tries
    %% ============================================================
    rect rgb(228, 252, 236)
        Note over PR,DS: Geocoding — match tokens against per-MWM name & category tries
        PR ->>+ GEO: InitGeocoder(Geocoder::Params) then GoInViewport() / GoEverywhere()
        loop for each candidate MWM in viewport / locality
            GEO ->>+ DS: query feature-name trie + category trie for m_tokens
            DS -->>- GEO: matching FeatureIDs (inverted-index postings)
            GEO ->> GEO: resolve address structure<br/>(locality / street / house-number)
        end
        GEO -->>- PR: emit candidate features as PreRankerResults
        PR ->> PR: PreRanker — dedup, apply distance/nearby thresholds,<br/>cheap pre-rank sort, keep top-N (batchSize)
    end

    %% ============================================================
    %% Ranking & incremental result emission
    %% ============================================================
    rect rgb(255, 246, 228)
        Note over PR,U: Ranking & results — full relevance scoring, streamed incrementally
        loop for each PreRanker batch (Ranker::UpdateResults)
            PR ->>+ RK: AddPreRankerResults(batch)
            RK ->>+ DS: ReverseGeocoder + RegionInfoGetter resolve display address/region
            DS -->>- RK: address string + localized region info
            RK ->> RK: MakeRankerResults — score relevance + distance-to-pivot + rank,<br/>GetBestMatchName (locale), honor m_limit / m_minDistanceBetweenResultsM
            alt one or more results in batch
                RK ->> RK: MakeResult(RankerResult, needAddress, needHighlighting)<br/>with highlight ranges
                RK -->> PR: Emitter::Emit -> Results container
                PR -->> U: SearchParams onResults(Results) — append to list (incremental UI update)
            else no matches for this batch
                PR -->> U: SearchParams onResults(empty) — UI keeps "Nothing found" state
            end
            RK -->>- PR: batch complete
        end
        RK ->> RK: SuggestStrings / ProcessSuggestions (query suggestions)
        PR -->>- ENG: Ranker::Finish(cancelled=false), Detach(handle)
        Note over ENG,U: Worker returns to MainLoop — FillSearchResultsMarks places result pins on the map.
    end

    %% ============================================================
    %% User selects a result -> place page
    %% ============================================================
    rect rgb(240, 234, 255)
        Note over U,FW: Selection — open place page for a result
        U ->>+ FW: tap search-result mark (m2::PointD)
        FW ->> FW: ShowSearchResults / UpdatePlacePageInfoForCurrentSelection(BuildInfo)
        FW ->> FW: SetViewportCenter(pt) — recenter map on selection
        FW -->>- U: GetCurrentPlacePageInfo() -> render place page<br/>(name, address, category, coordinates)
    end
```