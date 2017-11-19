# Database Schema

## `users`

column name       | data type | details
-----------       | --------- | -------
`id`              | integer   | not null, primary key
`username`        | string    | not null, indexed
`email`           | string    | not null, unique
`password_digest` | string    | not null
`session_token    | string    | not null, indexed, unique
`created_at       | datetime  | not null
`updated_at       | datetime  | not null 

Content in the first column | Content in the second column

## `workouts`

column name | data type | details
----------- | --------- |--------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column

## `routes`

column name | data type | details
----------- | --------- |--------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column