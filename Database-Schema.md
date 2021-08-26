# Postgres Database Schema

***

## `users` 
| column name     | type     | constraints               |
|-----------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `name`            | string   | not null, indexed         |
| `about`           | text     |                           |
| `education`       | text     |                           |
| `work`            | text     |                           |
| `password_digest` | integer  | not null                  |
| `session_token`   | integer  | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

* index on `name` and `session_token`,
* unique on `session_token`

