# System Dynamics 2 — Route Calculation & Turn-by-turn Navigation

This sequence diagram traces one full offline navigation session in MAPS.ME (omim), from the moment the user picks a destination to the "you have arrived" prompt. Everything happens against locally downloaded MWM map files — there is no network dependency for path-finding or guidance. The `Framework` facade hands the request to `RoutingManager`, which drives the stateful `RoutingSession`; the heavy A* search runs off the UI thread inside `AsyncRouter` → `IndexRouter`, reading the road graph from the `DataSource`. Once a `Route` is returned, the session enters the `OnRoute` state and consumes a stream of `location::GpsInfo` fixes from `LocationService`, matching each position onto the route, emitting turn-by-turn voice guidance, and triggering a fast local reroute (`AdjustRoute`) whenever the user drifts off-course.

```mermaid
sequenceDiagram
    autonumber
    participant User as 👤 User / UI Shell
    participant FW as 🎛️ Framework
    participant RM as 🧭 RoutingManager
    participant RS as 📍 RoutingSession
    participant AR as ⚙️ AsyncRouter
    participant IR as 🗺️ IndexRouter
    participant DS as 💾 DataSource
    participant LS as 🛰️ LocationService

    %% ============ PHASE 1: SET DESTINATION ============
    rect rgb(232, 242, 255)
    Note over User,RM: Phase 1 — Pick a destination and choose a transport profile (fully offline)
    User->>FW: long-tap POI or select a search result
    Note right of FW: place_page::Info built for the tapped feature<br/>via GetCurrentPlacePageInfo()
    User->>FW: tap "Route To" + choose profile<br/>car / pedestrian / bicycle / transit
    FW->>RM: SetRouter(RouterType::Vehicle)
    RM->>RM: SetRouterImpl(type)<br/>rebuild IndexRouter for the VehicleType
    RM->>FW: AddRoutePoint(start = my position)
    RM->>FW: AddRoutePoint(finish = destination)
    Note over RM: route points persisted as user marks<br/>through BookmarkManager (RouteMarkData)
    end

    %% ============ PHASE 2: BUILD ROUTE (BACKGROUND) ============
    rect rgb(235, 245, 235)
    Note over FW,DS: Phase 2 — Build the route asynchronously (A* over the offline index graph)
    User->>FW: confirm — start route build
    FW->>RM: BuildRoute(timeoutSec = 30)
    RM->>RS: BuildRoute(Checkpoints, GuidesTracks, timeoutSec)
    RS->>RS: m_state = RouteBuilding<br/>fire ChangeSessionStateCallback
    RS->>AR: CalculateRoute(checkpoints, startDir,<br/>adjustToPrevRoute = false, readyCb,<br/>needMoreMapsCb, progressCb, timeoutSec)
    Note right of AR: lock m_guard, store request,<br/>reset RouterDelegateProxy (cancel in-flight),<br/>m_hasRequest = true, notify m_threadCondVar
    AR-->>RS: request queued (returns immediately)
    RS-->>RM: build started (non-blocking)
    RM-->>FW: accepted

    par Worker thread — heavy computation
        AR->>AR: ThreadFunc() wakes on m_threadCondVar
        AR->>IR: CalculateRoute(...) via RouterDelegate
        IR->>IR: DoCalculateRoute — build IndexGraphStarter<br/>over WorldGraph, choose EdgeEstimator
        loop Per-MWM subroutes (Leaps / Joints / NoLeaps)
            IR->>+DS: read road features + index-graph section<br/>for the covered MWM(s)
            DS-->>-IR: RoadGraph edges, geometry, restrictions,<br/>speed & altitude data
            IR->>IR: AStarAlgorithm expands frontier,<br/>EdgeEstimator scores each segment
            IR->>AR: progress(percent) via delegate
            AR->>RS: ProgressCallback(percent)
            RS->>FW: forward % to routing UI
        end
        IR->>IR: DirectionsEngine reconstructs turns,<br/>builds SegmentedRoute + altitude profile
        IR-->>AR: Route + RouterResultCode
    and UI thread stays responsive
        Note over FW,User: DrapeEngine keeps rendering the map,<br/>spinner shows build progress
    end

    AR->>AR: LogCode(code, elapsedSec)

    alt code == NoError (route found)
        AR->>RS: ReadyCallbackOwnership(shared_ptr<Route>, NoError)
        RS->>RS: m_route = route<br/>m_state = RouteNotStarted
        RS->>RM: OnBuildRouteReady(route, NoError)
        RM->>RM: push subroutes to DrapeEngine<br/>(track handles in m_drapeSubroutes)
        RM->>FW: route ready — distance, ETA, altitude chart
        FW->>User: draw route line, show ETA + elevation
    else code == NeedMoreMaps (offline coverage gap)
        AR->>RS: NeedMoreMapsCallback(routeId, {absent country files})
        RS->>RM: missing MWM regions on the corridor
        RM->>FW: request download of absent regions
        FW->>User: prompt "Download {Country}.mwm to route here?"
        Note right of User: on download + registration,<br/>BuildRoute is retried automatically
    else code in {RouteNotFound, StartPointNotFound, ...}
        AR->>RS: ReadyCallbackOwnership(nullptr, RouteNotFound)
        RS->>RM: OnBuildRouteReady(_, RouteNotFound)
        RM->>FW: signal build failure
        FW->>User: show "No route could be built" error
    end
    end

    %% ============ PHASE 3: START FOLLOWING ============
    rect rgb(255, 248, 230)
    Note over User,RS: Phase 3 — Begin turn-by-turn navigation
    User->>FW: tap "Go"
    FW->>RM: FollowRoute()
    RM->>RS: enter following, m_isFollowing = true
    RM->>RM: DrapeEngine.FollowRoute(zoom, autoZoom, arrowGlued)
    RS->>RS: m_state = OnRoute
    RS->>FW: SetTurnNotificationsLocale(userLocale)
    end

    %% ============ PHASE 4: FOLLOW-GUIDANCE LOOP ============
    rect rgb(245, 238, 255)
    Note over LS,User: Phase 4 — Consume GPS fixes and guide the driver (repeats every location update)
    loop For each location::GpsInfo while m_state == OnRoute
        LS->>FW: onLocationUpdate(GpsInfo)
        FW->>+RS: OnLocationPositionChanged(gpsInfo)
        RS->>RS: MatchLocationToRoute — project point onto m_route,<br/>update m_proj, m_lastGoodPosition, passed distance
        Note right of RS: Extrapolator smooths position between fixes,<br/>tracking::Reporter logs the matched point

        alt On route (projection error within tolerance)
            RS->>RS: compute FollowingInfo (next maneuver, distance)
            RS->>RS: GenerateNotifications() via<br/>turns::sound::NotificationManager
            RS->>FW: FollowingInfo + voice string
            FW->>User: render maneuver arrow +<br/>speak "In 300 m, turn right"
            RS->>RS: SpeedCameraManager check + IsSpeedLimitExceeded()
            opt Speed camera ahead or over the limit
                RS->>FW: speed-camera / overspeed warning
                FW->>User: beep + camera icon + speed alert
            end
        else Off route (drift past m_moveAwayCounter threshold)
            RS->>RS: m_state = RouteNeedRebuild<br/>fire ChangeSessionStateCallback
            RS->>RM: reroute required
            RM->>RS: RebuildRoute(curPos, adjustToPrevRoute = true)
            RS->>AR: CalculateRoute(adjustToPrevRoute = true)<br/>supersede any in-flight request
            AR->>IR: AdjustRoute — splice curPos onto m_lastRoute<br/>using m_lastFakeEdges
            alt Local adjust succeeds
                IR-->>AR: Route + NoError (cheap local reroute)
            else Adjust fails
                IR->>IR: fallback to full DoCalculateRoute (A*)
                IR->>+DS: re-read road features for new corridor
                DS-->>-IR: RoadGraph edges + geometry
                IR-->>AR: Route + RouterResultCode
            end
            AR->>RS: rebuild ReadyCallback(newRoute, code)
            RS->>RS: replace m_route, ++m_routingRebuildCount<br/>m_state = OnRoute
            RS->>RM: refresh subroutes on DrapeEngine
            RM->>FW: updated route
            FW->>User: redraw route from current position
        end
        RS-->>-FW: state updated for this fix
    end
    end

    %% ============ PHASE 5: ARRIVAL ============
    rect rgb(230, 250, 245)
    Note over RS,User: Phase 5 — Arrival and teardown
    LS->>FW: onLocationUpdate(GpsInfo near finish)
    FW->>RS: OnLocationPositionChanged(gpsInfo)
    RS->>RS: MatchLocationToRoute detects end reached<br/>m_state = RouteFinished
    RS->>FW: ChangeSessionStateCallback(OnRoute → RouteFinished)
    FW->>User: announce "You have arrived", stop guidance
    User->>FW: dismiss navigation
    FW->>RM: CloseRouting(removeRoutePoints = true)
    RM->>RS: reset session, clear m_route
    RM->>RM: remove subroutes from DrapeEngine (clear m_drapeSubroutes)
    RM->>FW: routing closed, session idle (m_state = NoValidRoute)
    end
```

## Reading the diagram

- **`par` (Phase 2)** captures the essence of `AsyncRouter`: the A* search over the `WorldGraph` runs on a dedicated worker thread (`ThreadFunc`), while the UI thread continues rendering the map through `DrapeEngine`. Progress is streamed back via `ProgressCallback`.
- **First `alt` (build outcome)** enumerates the real `RouterResultCode` values: `NoError` draws the route, `NeedMoreMaps` triggers an offline map-download prompt for the absent `.mwm` regions on the corridor, and error codes such as `RouteNotFound` surface a failure toast.
- **`loop` (Phase 4)** is the follow-guidance cycle, driven one iteration per `location::GpsInfo`. `RoutingSession::MatchLocationToRoute` projects each fix onto the route; the `Extrapolator` smooths motion between fixes.
- **Nested `alt` (on-route vs. off-route)** shows the state machine branching: staying `OnRoute` emits turn notifications and speed-camera checks, whereas drifting past the `m_moveAwayCounter` threshold flips the state to `RouteNeedRebuild` and dispatches a fast `AdjustRoute` reroute, falling back to a full `DoCalculateRoute` A* search only if the local splice fails.
- **Activation bars on `DataSource`** highlight that every graph read — during both the initial build and any reroute — is served entirely from locally downloaded MWM files, keeping the whole navigation flow offline.