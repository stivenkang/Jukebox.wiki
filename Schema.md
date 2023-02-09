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
- `has_many songs`
- `has_many playlists`

## `songs`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `title`       | string    | not null,                      |
| `artist_id`   | string    | not null, indexed, foreign key |
| `album_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- indexed on `album_id`
- `belongs_to user`
- `belongs_to artist`
- `belongs_to playlist`
- `belongs_to album`


## `artists`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `name`        | string    | not null, indexed     |
| `description` | string    |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
- indexed on `name`
- `has_many songs`
- `has_many albums`

## `playlists`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `title`       | string    | not null, indexed     |
| `description` | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
- `belongs_to user`
- `has_many songs`

## `albums`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `title`       | string    | not null, indexed              |
| `artist_id`   | string    | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- indexed on `title`
- indexed on `artist_id`
- `has_many songs`
- `belongs_to artist`