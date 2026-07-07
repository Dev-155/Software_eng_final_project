# Class Diagram 3 — Routing & Turn-by-turn Navigation

## Introduction

MAPS.ME computes and follows routes entirely offline, over the same crowd-sourced OpenStreetMap data packaged in the downloaded per-country MWM files that feed the renderer and search. This diagram models the routing subsystem as it is wired in the omim `map/` and `routing/` modules. At the top sits `RoutingManager` (map layer), the orchestrator that the platform UI shells talk to: it owns the route-point marks, selects the transport profile (`RouterType`), pushes the finished route to the renderer as subroutes, and feeds the turn-by-turn UI. It delegates the actual navigation lifecycle to `RoutingSession` (routing layer), a stateful front door that owns the current `Route`, runs a `SessionState` state machine, matches incoming GPS onto the route, and produces voice guidance. Heavy path-finding is decoupled onto a worker thread by `AsyncRouter`, which drives a concrete `IRouter` — normally `IndexRouter`, which runs A* over the offline OSM index graph (`IndexGraphStarter` / `WorldGraph`) read from the `DataSource`. The diagram highlights the interface/realization seam (`IRouter` with pluggable car/pedestrian/bicycle/transit profiles), the ownership of the value-type `Route` model (`RouteSegment` + `Junction`), the result taxonomy (`RouterResultCode`), and the guidance path (`NotificationManager`).

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'fontSize':'13px','fontFamily':'Inter, Segoe UI, sans-serif'}}}%%
classDiagram
direction LR

%% ===================== Orchestration (map layer) =====================
class RoutingManager {
  -m_routingSession : RoutingSession
  -m_currentRouterType : RouterType
  -m_bmManager : BookmarkManager
  -m_drapeSubroutes : vector~DrapeID~
  -m_extrapolator : Extrapolator
  +BuildRoute(timeoutSec) void
  +FollowRoute() void
  +CloseRouting(removeRoutePoints) void
  +SetRouter(type) void
  +SetRouterImpl(type) void
  +OnBuildRouteReady(route, code) void
  +AddRoutePoint(markData) void
  +GetRoutePoints() vector~RouteMarkData~
  +RemoveRoutePoint(index) void
  +GetRouteFollowingInfo(info) bool
  +HasRouteAltitude() bool
  +SetTurnNotificationsLocale(locale) void
  +SetDrapeEngine(engine, is3dAllowed) void
}

%% ===================== Session state machine (routing layer) =====================
class RoutingSession {
  -m_router : unique_ptr~AsyncRouter~
  -m_route : shared_ptr~Route~
  -m_state : SessionState
  -m_isFollowing : bool
  -m_checkpoints : Checkpoints
  -m_moveAwayCounter : int
  -m_turnNotificationsMgr : NotificationManager
  -m_routingRebuildCount : int
  +Init(statsCb, pointCheckCb) void
  +SetRouter(router, absentFinder) void
  +BuildRoute(checkpoints, guides, timeoutSec) void
  +RebuildRoute(position, readyCb, timeoutSec, state, adjust) void
  +OnLocationPositionChanged(gpsInfo) SessionState
  +MatchLocationToRoute(gpsInfo, matchInfo) bool
  +GenerateNotifications(notifications) void
  +IsNavigable() bool
  +IsOnRoute() bool
  +IsFinished() bool
  +IsSpeedLimitExceeded() bool
}

%% ===================== Async wrapper + router interface =====================
class AsyncRouter {
  -m_thread : SimpleThread
  -m_router : shared_ptr~IRouter~
  -m_delegateProxy : RouterDelegateProxy
  -m_absentRegionsFinder : AbsentRegionsFinder
  -m_checkpoints : Checkpoints
  -m_adjustToPrevRoute : bool
  -m_hasRequest : bool
  -m_routeCounter : uint64
  +SetRouter(router, absentFinder) void
  +CalculateRoute(checkpoints, direction, adjust, readyCb, timeoutSec) void
  +SetGuidesTracks(guides) void
  +ClearState() void
  +FindClosestProjectionToRoad(point, dir, radius, proj) bool
  -ThreadFunc() void
  -LogCode(code, elapsed) void
}

class IRouter {
  <<interface>>
  +GetName() string
  +SetGuides(guides) void
  +CalculateRoute(checkpoints, startDirection, adjustToPrevRoute, delegate, route) RouterResultCode
  +FindClosestProjectionToRoad(point, direction, radius, proj) bool
  +ClearState() void
}

class IndexRouter {
  -m_vehicleType : VehicleType
  -m_loadAltitudes : bool
  -m_dataSource : DataSource
  -m_roadGraph : FeaturesRoadGraph
  -m_estimator : EdgeEstimator
  -m_directionsEngine : DirectionsEngine
  -m_lastRoute : SegmentedRoute
  -m_guides : GuidesConnections
  +CalculateRoute(checkpoints, startDirection, adjust, delegate, route) RouterResultCode
  +FindClosestProjectionToRoad(point, direction, radius, proj) bool
  +DoCalculateRoute(checkpoints, startDirection, delegate, route) RouterResultCode
  +CalculateSubrouteLeapsOnlyMode(...) RouterResultCode
  +CalculateSubrouteJointsMode(...) RouterResultCode
  +CalculateSubrouteNoLeapsMode(...) RouterResultCode
  +AdjustRoute(checkpoints, startDirection, delegate, route) RouterResultCode
}

class RouterDelegate {
  -m_progressCallback : ProgressCallback
  -m_pointCallback : PointCheckCallback
  -m_timeoutSec : uint32
  +OnProgress(progress) void
  +OnPointCheck(point) void
  +Cancel() void
  +IsCancelled() bool
}

%% ===================== Offline graph + map data =====================
class IndexGraphStarter {
  -m_graph : WorldGraph
  -m_start : FakeVertex
  -m_finish : FakeVertex
  +GetGraph() WorldGraph
  +ConvertToReal(segment) Segment
  +CalcSegmentWeight(segment) RouteWeight
  +GetPoint(segment, front) PointD
  +GetRouteSegments(segments, route) void
}

class DataSource {
  +RegisterMap(localFile) RegResult
  +GetMwmIdByCountryFile(country) MwmId
  +ReadFeature(fn, id) void
  +GetMwmsInfo() vector~MwmInfo~
}

%% ===================== Route model (value types) =====================
class Route {
  -m_routeSegments : vector~RouteSegment~
  -m_poly : FollowedPolyline
  -m_routingSettings : RoutingSettings
  -m_subrouteAttrs : vector~SubrouteAttrs~
  +IsValid() bool
  +GetTotalDistanceMeters() double
  +GetTotalTimeSec() double
  +GetCurrentTurn(dist, turn) bool
  +GetNextTurns(turns) bool
  +MoveIterator(gpsInfo) void
  +GetFollowedPolyline() FollowedPolyline
  +GetRouteSegments() vector~RouteSegment~
}

class RouteSegment {
  -m_segment : Segment
  -m_turn : TurnItem
  -m_junction : Junction
  -m_streetName : string
  -m_distFromBeginningMeters : double
  -m_timeFromBeginningS : double
  -m_traffic : SpeedGroup
  +GetJunction() Junction
  +GetTurn() TurnItem
  +GetDistFromBeginningMeters() double
  +GetRoadNameInfo() RoadNameInfo
  +GetSpeedLimit() SpeedInUnits
}

class Junction {
  -m_point : PointD
  -m_altitude : Altitude
  +GetPoint() PointD
  +GetAltitude() Altitude
}

%% ===================== Guidance =====================
class NotificationManager {
  -m_settings : Settings
  -m_locale : string
  -m_turnNotificationEnabled : bool
  +GenerateTurnNotifications(turnsDist, notifications) void
  +GenerateFirstNotification(info) void
  +SetLocale(locale) void
  +Enable(enable) void
  +Reset() void
}

%% ===================== Enumerations =====================
class RouterType {
  <<enumeration>>
  Vehicle
  Pedestrian
  Bicycle
  Taxi
  Transit
  Count
}

class RouterResultCode {
  <<enumeration>>
  NoError
  Cancelled
  NoCurrentPosition
  InconsistentMWMandRoute
  RouteFileNotExist
  StartPointNotFound
  EndPointNotFound
  PointsInDifferentMWM
  RouteNotFound
  NeedMoreMaps
  InternalError
  FileTooOld
  IntermediatePointNotFound
  TransitRouteNotFoundNoNetwork
  TransitRouteNotFoundTooLongPedestrian
  RouteNotFoundRedressRouteError
  HasWarnings
}

class SessionState {
  <<enumeration>>
  NoValidRoute
  RouteBuilding
  RouteNotStarted
  OnRoute
  RouteNeedRebuild
  RouteFinished
  RouteNoFollowing
  RouteRebuilding
}

%% ===================== Relationships =====================
%% Orchestration
RoutingManager --> RoutingSession : drives m_routingSession
RoutingManager --> RouterType : m_currentRouterType
RoutingManager ..> Route : OnBuildRouteReady(route)
RoutingManager ..> RouterResultCode : handles outcome

%% Session internals
RoutingSession *-- "1" AsyncRouter : m_router
RoutingSession o-- "1" Route : m_route
RoutingSession --> SessionState : m_state
RoutingSession *-- "1" NotificationManager : m_turnNotificationsMgr
RoutingSession ..> RouterResultCode : reports

%% Async wrapper + router hierarchy
AsyncRouter o-- "1" IRouter : m_router
AsyncRouter *-- "1" RouterDelegate : m_delegateProxy
IndexRouter ..|> IRouter : realizes
IRouter ..> Route : fills
IRouter ..> RouterDelegate : cancellation / progress
IRouter ..> RouterResultCode : returns

%% Graph + map data
IndexRouter --> IndexGraphStarter : builds A* graph
IndexRouter --> DataSource : reads MWM features
IndexGraphStarter --> DataSource : loads road geometry

%% Route model composition
Route *-- "*" RouteSegment : m_routeSegments
RouteSegment *-- "1" Junction : m_junction

%% Guidance dependency
NotificationManager ..> RouteSegment : reads TurnItem

note for IndexRouter "One IndexRouter per profile, selected by VehicleType (Car, Pedestrian, Bicycle). Transit routing layers a TransitGraph over the same starter; Taxi is delegated to an external provider."
```

## Explanation

**Orchestration seam (map → routing).** `RoutingManager` is the only routing class the Android/iOS shells (and `Framework`) touch directly. `Framework` holds it by value and exposes it via `GetRoutingManager()`. It translates UI intent into session calls: `AddRoutePoint`/`RemoveRoutePoint` stage checkpoints as user marks through `BookmarkManager`, `SetRouter(RouterType)` chooses the profile, and `BuildRoute(timeoutSec)` kicks off computation. When a result arrives, `RoutingManager::OnBuildRouteReady(Route const&, RouterResultCode)` renders it by pushing subroutes to the `DrapeEngine` (tracked in `m_drapeSubroutes`) and, on `FollowRoute()`, drives the turn-by-turn HUD via `GetRouteFollowingInfo`.

**State machine (`RoutingSession` + `SessionState`).** `RoutingSession` owns the current `Route` (an aggregation via `shared_ptr<Route>`, hence `o--`) and runs the `SessionState` machine: `RouteBuilding → RouteNotStarted → OnRoute → RouteFinished`, with `RouteNeedRebuild`/`RouteRebuilding` handling drift. Each incoming `location::GpsInfo` flows through `OnLocationPositionChanged` → `MatchLocationToRoute`, which projects the fix onto the polyline; once `m_moveAwayCounter` passes threshold the state flips to `RouteNeedRebuild`, firing a fast `AdjustRoute` reroute. `GenerateNotifications` drives the owned `NotificationManager` (composition, `*--`, since it is a value member) to emit voice prompts.

**Interface/realization (`IRouter`).** Route computation is abstracted behind the `<<interface>> IRouter`. `AsyncRouter` holds it as `shared_ptr<IRouter>` (`o--`) and runs `CalculateRoute` on its own `SimpleThread`, superseding any in-flight request and reporting back through the owned `RouterDelegate` (`*--`) for cancellation and progress. `IndexRouter` is the primary realization (`..|>`); pedestrian, bicycle, and car are the same class parameterized by `VehicleType`, while transit adds a graph layer and taxi is delegated externally (see note). `CalculateRoute` returns a `RouterResultCode`, the shared outcome taxonomy that both `AsyncRouter` and `RoutingSession` branch on (`NeedMoreMaps`, `RouteNotFound`, etc.).

**Offline graph and data.** `IndexRouter::DoCalculateRoute` builds an `IndexGraphStarter` over a `WorldGraph` and runs A*, decomposed into per-MWM subroutes (`CalculateSubrouteLeapsOnlyMode` / `JointsMode` / `NoLeapsMode`), reading road geometry from the `DataSource` (the same MWM data source the renderer and search use). `DirectionsEngine` reconstructs maneuvers into the output `Route`.

**Route model.** `Route` is a value type composed of an ordered `vector<RouteSegment>` (`*--`); each `RouteSegment` carries its `Segment`, a `TurnItem`, per-segment distance/time, traffic `SpeedGroup`, and a `Junction` (`geometry::PointWithAltitude`, `*--`) giving the point and altitude used for the elevation profile and turn geometry. `NotificationManager` reads each segment's `TurnItem` to time its guidance, closing the loop from computation back to the driver.