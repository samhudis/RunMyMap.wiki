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

## `runs`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `route`           | polyline  | not null,                 |         
| `user_id`         | integer   | not null, foreign_key     |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `comments`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `body`            | string    | not null,                 |
| `user_id`         | integer   | not null, foreign_key     |         
| `run_id`          | integer   | not null, foreign_key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `friends`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | string    | not null, foreign_key     |
| `friend_id`       | string    | not null, foreign_key     |     
| `status`          | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
