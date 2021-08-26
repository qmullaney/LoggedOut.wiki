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

* index on `name` and `session_token`
* unique on `session_token`

***

## `posts`
| column name | type     | constraints                    |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `body`        | text     |                                |
| `position`    | string   | not null                       |
| `author_id`   | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* index on `author_id`
* foreign key `author_id` references primary key `user_id`

## `connections`

| column name  | type     | constraints                    |
|--------------|----------|--------------------------------|
| `id`           | integer  | not null, primary key          |
| `connector_id` | integer  | not null, indexed, foreign key |
| `connectee_id` | integer  | not null, indexed, foreign key |
| `created_at`   | datetime | not null                       |
| `updated_at`   | datetime | not null                       |
* `connector_id` and `connectee_id` are foreign keys that point to `users` id
* index on [`:connector_id`, `:connect_id`], unique: true
* index on `connectee_id`

## `comments`
| column name | type     | constraints                    |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `body`        | text     | not null                       |
| `author_id`   | integer  | not null, indexed, foreign key |
| `post_id`     | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |
* index on `author_id` and `post_id`
* `author_id` refers to `users`
* `post_id` refers to `posts`

## `likes`
| column name   | type     | constraints                    |
|---------------|----------|--------------------------------|
| id            | integer  | not null, primary key          |
| liker_id      | integer  | not null, indexed, foreign key |
| likeable_id   | integer  | not null, indexed, foreign key |
| likeable_type | string   | not null, indexed              |
| created_at    | datetime | not null                       |
| updated_at    | datetime | not null                       |

* indexed on `liker_id` and [`:likeable_type`, `:likeable_id`, `:liker_id`], unique: true
* `liker_id` referes to `users`
* `likeable_id` refers to either `comments` or `posts`
* `likeable_type` will have "post" or "comment", because it is a polymorphic association and either thing can be liked