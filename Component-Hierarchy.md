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
   - `WorkoutsIndexContainer`
     - `WorkoutsIndex`
       - `WorkoutsIndexItem`
         - State: `workouts[:id]`, `ui`

 - `MainPage`
   - `WorkoutShowContainer`
     - `WorkoutShow`
       - State: `workouts[:id]`, `ui`

 - `MainPage`
   - `WorkoutFormContainer`
     - `WorkoutForm`
       - State: `errors.workoutForm`

## Routes
 - `MainPage`
   - `RoutesIndexContainer`
     - `RoutesIndex`
       - `RoutesIndexItem` 
         - State: `routes[:id]`, `ui`
 
- `MainPage`
   - `RouteShowContainer`
     - `RouteShow`
       - State: `workouts[:id]`, `ui`

 - `MainPage`
   - `RouteFormContainer`
     - `RouteForm`
       - State: `errors.routeForm`

## Profile
 - `MainPage`
   - `ProfileIndexContainer`
     - `WorkoutIndex`
       - `WorkoutIndexItem`
         - State: `workouts[:id]`, `ui`
     - `RouteIndex`
       - `RouteIndexItem`
         - State: `routes[:id]`, `ui`

## Session
- `MainPage`
  - `SessionFormContainer`
    - `SessionForm`
      - State: `errors.login`
