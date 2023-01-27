# Postgres Database Schema

## `users`
| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has many songs`
- `has many playlists`

## `songs`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `title`       | string    | not null, indexed              |
| `artist`      | string    | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- `belongs to user`
- `belongs to artist`
- `belongs to playlist`
- `belongs to album`


## `artists`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `author_id`   | string    | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
- `has many songs`
- `has many albums`

## `playlists`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `title`       | string    | not null, indexed     |
| `description` | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
- `belongs to user`
- `has many songs`

## `albums`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `title`       | string    | not null, indexed     |
| `artist`      | string    | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
- `has many songs`
- `belongs to artist`