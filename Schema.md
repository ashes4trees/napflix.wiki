# Postgres Database Schema


### `users`

| column name | type        | details          |
| ----------- | ----------- | -------          |
| `id`        | integer     | not null, unique, primary key |
| `email` | string | not null, indexed, unique |
| `session_token` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `session_token, unique: true`
* index on `email, unique: true`

### `profiles`

| column Name | type        | details          |
| ----------- | ----------- | ---------------- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `user_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `user_id`
* `user_id` references `users`
* index on `[:name, :user_id], unique: true`

### `lists`

| column name | type | details |
| ----------- | ---- | ------- |
| `id` | integer | not null, primary key |
| `profile_id` | integer | not null, indexed, foreign key |
| `movie_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:movie_id, :profile_id], unique: true`
* `profile_id` references `profiles`
* `movie_id` references `movies`

### `movies`

| column name | type | details |
| ----------- | ---- | ------- |
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `year` | integer | not null |
| `summary` | text | not null |
| `length` | integer | not null |
| `rating` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title`


### `genres`

| column name | type | details |
| ----------- | ---- | ------- |
| `id` | integer | not null, primary key |
| `genre` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### `categories`

| column name | type | details |
| ----------- | ---- | ------- |
| `id` | integer | not null, primary key |
| `genre_id` | integer | not null, indexed, foreign key |
| `movie_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:movie_id, :genre_id], unique: true`

## Bonuses

### `actors`

| column name | type | details |
| ----------- | ---- | ------- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `movie_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `[:movie_id, :id], unique: true`






