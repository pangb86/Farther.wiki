# Component Hierarchy
## Functional Component Hierarchy
 - `Root`
   - `App`
     - `NavBar`
     - `MainPage`
     - `Footer`

## Nav Bar
 - `SessionButtonsContainer`
   - `SessionButtons`

## Workouts
 - `MainPage`
   - `WorkoutsIndexContainer`
     - `WorkoutsIndex`
       - `WorkoutsIndexItem`

 - `MainPage`
   - `WorkoutShowContainer`
     - `WorkoutShow`
 - `MainPage`
   - `WorkoutFormContainer`
     - `WorkoutForm`

## Routes
  - `RoutesIndexContainer`
    - `RoutesIndex`
      - `RoutesIndexItem` 

 - `RouteShowContainer`
   - `RouteShow`

  - `RouteFormContainer`
    - `RouteForm`

## Profile
 - `ProfileIndexContainer`
   - `WorkoutIndex`
     - `WorkoutIndexItem`
   - `RouteIndex`
     - `RouteIndexItem`

## Session
 - `SessionFormContainer`
   - `SessionForm`
