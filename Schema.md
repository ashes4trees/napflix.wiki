# Postgres Database Schema


### Users

| Column Name | Type        | Details          |
| ----------- | ----------- | -------          |
| `id`        | integer     | not null, unique, primary key |
| `email` | string | not null, unique |
| `username`  | string | not null         |
| `name` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

### Profiles

| Column Name | Type        | Details          |
| ----------- | ----------- | ---------------- |

### Lists

| Column Name | Type | Details |
| ----------- | ---- | ------- |



