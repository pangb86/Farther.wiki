# HTML
 - `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
 - `POST /api/users` - sign up
## `session`
 - `POST /api/session` - log in
 - `DELETE /api/session` - log out
## `workouts`
 - `GET /api/workouts` - return relevant workouts
 - `GET /api/workouts/:id` - returns workout
 - `POST /api/workouts` - creates a workout
 - `DELETE /api/workouts/:id` - remove a workout
## `routes` 
 - `GET /api/routes` - return relevant routes
 - `GET /api/routes/:id` - returns routes
 - `POST /api/routes` - creates a route
 - `DELETE /api/routes/:id` - remove a route

# Frontend Routes
 - `/splash` - splash page
 - `/login` - log in
 - `/signup` - sign up
 - `/workouts` - workout index, homepage
 - `/routes` - routes index
 - `/users/:userId` - user profile 
 - `/workouts/new` - create a workout
 - `/routes/new` - create a route
 - `/workouts/:workoutId` - show a workout
 - `/routes/:routeId` - show a route