# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |   
| `age`             | integer   |                           |        
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `tracks`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `artist_id`   | integer   | not null, foreign key |
| `title`       | string    | not null              |
| `genre`       | string    |                       |
| `description` | text      |                       |
| `caption`     | string    |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- `artist_id` references `users`

## `comments`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `author_id`  | integer   | not null, foreign key |
| `track_id`   | integer   | not null, foreign key |
| `body`       | text      | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `author_id` references `users`
- `track_id` referencers `tracks`

## `likes`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `liker_id`   | integer   | not null, foreign key |
| `track_id`   | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `liker_id` references `users`
- `track_id` references `tracks`




