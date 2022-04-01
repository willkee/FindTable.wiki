[Database Schema](https://dbdiagram.io/d/6243865abed61838732107ce)

![Database Schema](https://github.com/willkee/FindTable/blob/main/app/static/images/database-schema-version7.png)

## users

| column name     | data type     | details               |
|-----------------|---------------|-----------------------|
| id              | integer       | not null, primary key |
| first_name      | varchar(50)   | not null              |
| last_name       | varchar(50)   | not null              |
| email           | varchar(255)  | not null, unique      |
| age             | integer       | not null              |
| hashed_password | binary string | not null              |
| business_owner  | boolean       | default: False        |
| created_at      | timestamp     | not null              |
| updated_at      | timestamp     | not null              |

## restaurants

| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | not null, primary key |
| name           | varchar(255)  | not null              |
| price_rating   | integer       | not null              |
| img_url        | varchar(2048) | not null              |
| menu_url       | varchar(2048) |                       |
| max_capacity   | integer       | not null              |
| hour_open      | time          | not null              |
| hour_closed    | time          | not null              |
| phone_number   | varchar(10)   | not null              |
| website        | varchar(2048) |                       |
| street_address | varchar(255)  | not null              |
| borough        | varchar(30)   | not null              |
| accessible     | boolean       | default: False        |
| created_at     | timestamp     | not null              |
| updated_at     | timestamp     | not null              |

## reservations

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| restaurant_id | integer   | not null, foreign key |
| people        | integer   | not null              |
| date          | date      | not null              |
| time          | time      | not null              |
| created_at    | timestamp | not null              |
| updated_at    | timestamp | not null              |

* user_id references users table
* restaurant_id references restaurants table

## reviews

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| restaurant_id | integer   | not null, foreign key |
| stars         | integer   | not null              |
| review        | text      | not null              |
| created_at    | timestamp | not null              |
| updated_at    | timestamp | not null              |

* user_id references users table
* restaurant_id references restaurants table

## favorites

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| restaurant_id | integer   | not null, foreign key |
| created_at    | timestamp | not null              |
| updated_at    | timestamp | not null              |

* user_id references users table
* restaurant_id references restaurants table

## restaurant_settings

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| restaurant_id | integer   | not null, foreign key |
| setting_id    | integer   | not null, foreign key |

* Join Table:
  * restaurant_id references restaurants table
  * setting_id references settings table

## settings

| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | not null, primary key |
| type        | varchar(50) | not null              |
| created_at  | timestamp   | not null              |
| updated_at  | timestamp   | not null              |

## restaurant_cuisines

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| restaurant_id | integer   | not null, foreign key |
| cuisine_id    | integer   | not null, foreign key |

* Join Table:
  * restaurant_id references restaurants table
  * cuisine_id references settings table

## cuisines

| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | not null, primary key |
| type        | varchar(50) | not null              |
| created_at  | timestamp   | not null              |
| updated_at  | timestamp   | not null              |

