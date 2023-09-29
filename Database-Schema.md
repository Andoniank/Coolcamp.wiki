# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | non null, primary key     |
| `email`           | string    | not null, indexed, unqiue |
| `first_name`      | string    | not null,                 |
| `last_name`       | string    | not null,                 |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_tokenm unique: true`
* `has_many :sites`
* `has_many :reservations`
* `has_many :reviews`
