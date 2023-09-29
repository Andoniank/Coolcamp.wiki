# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | non null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token unique: true`
* `has_many :sites`
* `has_many :reservations`
* `has_many :reviews`

## `sites`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | non null, primary key          |
| `name`            | string    | not null, indexed, unique      |
| `address`         | string    | not null, indexed, unique      |
| `description`     | string    | not null                       |
| `host_id`         | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `host_id` references `users`
* index on `name, unique: true`
* index on `address, unique: true`
* index on `host_id`
* `belongs_to :user`

