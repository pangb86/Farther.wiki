# Component Hierarchy
## Functional Component Hierarchy
 - `Root`
   - `App`
     - `NavBar`
     - `MainPage`
     - `Footer`

## Nav Bar
 - `NavBar`
   - `SessionButtonsContainer`
     - `SessionButtons`
       - State: `session`

## Workouts
 - `MainPage`
   - Route: `/workouts`
   - `WorkoutsIndexContainer`
     - `WorkoutsIndex`
       - `WorkoutsIndexItem`
         - State: `workouts[:id]`, `ui`

 - `MainPage`
   - Route: `/workouts/:workoutId`
   - `WorkoutShowContainer`
     - `WorkoutShow`
       - State: `workouts[:id]`, `ui`

 - `MainPage`
   - Route: `/workouts/new`
   - `WorkoutFormContainer`
     - `WorkoutForm`
       - State: `errors.workoutForm`

## Routes
 - `MainPage`
   - Route: `/routes`
   - `RoutesIndexContainer`
     - `RoutesIndex`
       - `RoutesIndexItem` 
         - State: `routes[:id]`, `ui`
 
- `MainPage`
   - Route: `/routes/:routeId`
   - `RouteShowContainer`
     - `RouteShow`
       - State: `workouts[:id]`, `ui`

 - `MainPage`
   - Route: `/routes/new`
   - `RouteFormContainer`
     - `RouteForm`
       - State: `errors.routeForm`

## Profile
 - `MainPage`
   - Route: `/user/:userId`
   - `ProfileIndexContainer`
     - `WorkoutIndex`
       - `WorkoutIndexItem`
         - State: `workouts[:id]`, `ui`
     - `RouteIndex`
       - `RouteIndexItem`
         - State: `routes[:id]`, `ui`

## Session
- `MainPage`
  - Route: `/login`
  - `SessionFormContainer`
    - `SessionForm`
      - State: `errors.login`
