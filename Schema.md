# Postgres Database Schema

## `users`

| column name       | data type | details                             |
|-------------------|-----------|-------------------------------------|
| `id`              | integer   | not null, primary key               |
| `email`           | string    | not null, indexed, unique           |
| `name`            | string    | not null                            |
| `phone_number`    | string    | not null, indexed, unique, limit 11 |
| `password_digest` | string    | not null                            |
| `session_token`   | string    | not null, indexed, unique           |
| `created_at`      | datetime  | not null                            |
| `updated_at`      | datetime  | not null                            |

index on `email, unique: true`  
index on` session_token, unique: true`  
has_many `favorited_listings`  
has_many `tracked_searches`  

## `listings`

| column name                | data type | details                   |
|----------------------------|-----------|---------------------------|
| `id`                       | integer   | not null, primary key     |
| `address`                  | string    | not null, indexed, unique |
| `area`                     | string    | not null                  |
| `neighborhood`             | string    | not null                  |
| `latitude`                 | float     | not null                  |
| `longitude`                | float     | not null                  |
| `category`                 | string    | not null                  |
| `image_url`                | string    | not null                  |
| `price`                    | integer   | not null                  |
| `bedrooms`                 | integer   | not null                  |
| `baths`                    | integer   | not null                  |
| `description`              | text      | not null                  |
| `square_feet`              | integer   | not null                  |
| `dollars_per_sq_ft`        | integer   | not null                  |
| `broker_fee`               | boolean   | not null                  |
| `outdoor_space`            | boolean   | not null                  |
| `dishwasher`               | boolean   | not null                  |
| `washer_dryer_in_unit`     | boolean   | not null                  |
| `washer_dryer_in_building` | boolean   | not null                  |
| `guarantors_accepted`      | boolean   | not null                  |
| `furnished`                | boolean   | not null                  |
| `fireplace`                | boolean   | not null                  |
| `central_air`              | boolean   | not null                  |
| `city_view`                | boolean   | not null                  |
| `park_view`                | boolean   | not null                  |
| `skyline_view`             | boolean   | not null                  |
| `water_view`               | boolean   | not null                  |
| `elevator`                 | boolean   | not null                  |
| `doorman`                  | boolean   | not null                  |
| `gym`                      | boolean   | not null                  |
| `garage_parking`           | boolean   | not null                  |
| `pets_allowed`             | boolean   | not null                  |
| `swimming_pool`            | boolean   | not null                  |
| `leasing_launch_date`      | string    | not null                  |
| `listing_agent`            | string    | not null                  |
| `created_at`               | datetime  | not null                  |
| `updated_at`               | datetime  | not null                  |

index on `address, unique: true`  
has_many `favorites`

## `searches`

| column name                | data type | details                        |
|----------------------------|-----------|--------------------------------|
| `id`                       | integer   | not null, primary key          |
| `user_id`                  | integer   | not null, indexed, foreign_key |
| `neighborhood`             | string    | not null                       |
| `category`                 | string    | not null                       |
| `min_price`                | integer   | not null                       |
| `max_price`                | integer   | not null                       |
| `bedrooms`                 | integer   | not null                       |
| `baths`                    | integer   | not null                       |
| `broker_fee`               | boolean   | not null                       |
| `square_feet`              | integer   | not null                       |
| `move_in_date`             | date      | not null                       |
| `outdoor_space`            | boolean   | not null                       |
| `dishwasher`               | boolean   | not null                       |
| `washer_dryer_in_unit`     | boolean   | not null                       |
| `washer_dryer_in_building` | boolean   | not null                       |
| `guarantors_accepted`      | boolean   | not null                       |
| `furnished`                | boolean   | not null                       |
| `fireplace`                | boolean   | not null                       |
| `central_air`              | boolean   | not null                       |
| `city_view`                | boolean   | not null                       |
| `park_view`                | boolean   | not null                       |
| `skyline_view`             | boolean   | not null                       |
| `water_view`               | boolean   | not null                       |
| `elevator`                 | boolean   | not null                       |
| `doorman`                  | boolean   | not null                       |
| `gym`                      | boolean   | not null                       |
| `garage_parking`           | boolean   | not null                       |
| `pets_allowed`             | boolean   | not null                       |
| `swimming_pool`            | boolean   | not null                       |
| `saved_search`             | boolean   | not null                       |
| `created_at`               | datetime  | not null                       |
| `updated_at`               | datetime  | not null                       |

index on `user_id`  
`user_id` references `users`  
belongs_to `user`  

## `favorited_listings`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `listing_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

index on `user_id`  
index on `listing_id`  
index on `[:user_id, :listing_id], unique: true`  
`user_id` references `users`  
`listing_id` references `listings`  
belongs_to `user`  
belongs_to `listing`  