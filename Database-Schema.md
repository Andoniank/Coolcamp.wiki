# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | non null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `zipcode`         | string    | not null                  |
| `is_host`         | boolean   | not null, default: false  |
| `phone_number`    | string    |                           |
| `bio`             | string    |                           |
| `address`         | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token unique: true`
* `has_many :campsites`
* `has_many :reservations`
* `has_many :reviews`
* `has_many :campsite_favorites`
* `has_many :reviews_for_own_campsites`
* `has_one_attached :photo`


## `campsites`
| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | bigint    | non null, primary key          |
| `name`                | string    | not null, indexed, unique      |
| `location`            | string    | not null, indexed, unique      |
| `acres`               | integer   | not null                       |
| `number_of_sub_sites` | integer   | not null                       |
| `lodging`             | boolean   | not null                       |
| `rv`                  | boolean   | not null                       |
| `tents`               | boolean   | not null                       |
| `activities`          | text      | array: true                    |
| `natural_features`    | text      | array: true                    |
| `description`         | text      | not null                       |
| `host_id`             | integer   | not null, indexed, foreign key |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |
* `host_id` references `users`
* index on `name, unique: true`
* index on `location, unique: true`
* index on `host_id`
* `belongs_to :host`
* `has_many :sub_campsites`


## `sub_campsites`
| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | bigint    | non null, primary key          |
| `name`                | string    | not null, indexed, unique      |
| `type`                | string    | not null                       |
| `max_guests`          | integer   | not null                       |
| `description`         | text      | not null                       |
| `daily_rates`         | integer   | not null                       |
| `amenities`           | text      | array: true                    |
| `campsite_id`         | bigint    | not null, indexed, foreign key |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |
* `campsite_id` references `campsites`
* indexed on `name, unique: true`
* indexed on `campsite_id`
* `belongs_to :campsite`
* `has_many :reviews`
* `has_many :reservations`
* `has_many_attached :photos`


## `reservations`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | non null, primary key          |
| `start_date`      | datetime  | not null                       |
| `end_date`        | datetime  | not null                       |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `sub_campsite_id` | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `user_id` references `users`
* `sub_campsite_id` references `sub_campsites`
* index on `[:user_id, :sub_campsite_id]`
* `belongs_to :user`
* `belongs_to :sub_campsite`

## `reviews`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | non null, primary key          |
| `recommend`       | boolean   | not null                       |
| `description`     | text      | not null                       |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `sub_campsite_id` | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `user_id` references `users`
* `sub_campsite_id` references `sub_campsites`
* index on `[:user_id, :sub_campsite_id]`
* `belongs_to :user`
* `belongs_to :sub_campsite`

## `favorites` (joins table)
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | non null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `campsite_id`     | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `user_id` references `users`
* `campsite_id` references `campsites`
* index on `[:user_id, :campsite_id]`
* `belongs_to :user`
* `belongs_to :campsite`
