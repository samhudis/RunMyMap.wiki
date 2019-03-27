# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on username, unique: true
+ index on session_token, unique: true

## Runs
* id, integer, not_null, primary_key
* name, string, not_null
* route, polyline string, not_null
* user_id, integer, not_null,foreign_key
* created_at, datetime, not_null
* updated_at, datetime, not_null

## Comments
* id, integer, not_null, primary_key
* body, text, not_null
* user_id, integer, not_null, foreign_key
* run_id, integer, not_null, foreign_key
* created_at, datetime, not_null
* updated_at, datetime, not_null

## Friends
* id, integer, not_null, primary_key
* user_id, integer, not_null, foreign_key
* friend_id, integer, not_null, foreign_key
* status, string, not_null
* created_at, datetime, not_null
* updated_at, datetime, not_null
