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
* `has_many :campsites`
* `has_many :reservations`
* `has_many :reviews`

## `campsites`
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

## `camp_sites`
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

## `reservations`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | non null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `campsite_id`     | integer   | not null, indexed, foreign key |
| `dates`           | integer   | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `user_id` references `users`
* `campsite_id` references `campsites`
* index on `[:user_id, :campsite_id], unique: true`
* index on `:dates, unique: true`
* `belongs_to :user`
* `belongs_to :campsite`

## `campsite_reviews`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | non null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `campsite_id`     | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `user_id` references `users`
* `campsite_id` references `campsites`
* index on `[:user_id, :campsite_id], unique: true`
* `belongs_to :user`
* `belongs_to :campsite`

## `user_reviews`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | non null, primary key          |
| `host_id`         | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed, foreign key |
| `body`            | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `user_id` references `users`
* `host_id` references `users`
* index on `[:user_id, :host_id], unique: true`
* `belongs_to :user`
* `belongs_to :host`