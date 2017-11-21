# Database Schema

## `users`

column name       | data type | details
-----------       | --------- | -------
`id`              | integer   | not null, primary key
`username`        | string    | not null, indexed
`email`           | string    | not null, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null 

## `workouts`

column name       | data type | details
----------------- | --------- | -------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`description`     | text      | not null
`duration`        | integer   | not null
`speed`           | float     | not null
`user_id`         | integer   | not null, indexed, foreign key
`route_id`        | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null 

## `routes`

column name       | data type | details
----------------- | --------- | -------
`id`              | integer   | not null, primary key
`title`           | string    | not null
`start_point`     | float     | not null
`end_point`       | float     | not null
`type`            | string    | not null
`distance`        | float     | not null
`elevation`       | integer   | not null
`user_id`         | integer   | not null, indexed, foreign key
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null 