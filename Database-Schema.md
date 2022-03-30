[Database Schema](https://dbdiagram.io/d/6243865abed61838732107ce)

![Database Schema](https://github.com/willkee/FindTable/blob/main/app/static/images/database-schema-3-29-22-version2.png)

## users

| column name     | data type     | details               |
|-----------------|---------------|-----------------------|
| id              | integer       | not null, primary key |
| first_name      | varchar(50)   | not null              |
| last_name       | varchar(50)   | not null              |
| email           | varchar(255)  | not null, unique      |
| age             | integer       | not null              |
| hashed_password | binary string | not null              |
| created_at      | timestamp     | not null              |
| updated_at      | timestamp     | not null              |

## restaurants


| column name  | data type     | details               |
|--------------|---------------|-----------------------|
| id           | integer       | not null, primary key |
| name         | varchar(255)  | not null              |
| price        | integer       | not null              |
| img_url      | varchar(2048) | not null              |
| menu_url     | varchar(2048) | not null              |
| max_capacity | integer       | not null              |
| hours_open   | time          | not null              |
| hours_closed | time          | not null              |
| phone_number | varchar(10)   | not null              |
| website      | varchar(2048) |                       |
| location     | varchar(255)  | not null              |
| accessible   | boolean       | default: False        |
| takeout      | boolean       | default: False        |
| delivery     | boolean       | default: False        |
| created_at   | timestamp     | not null              |
| updated_at   | timestamp     | not null              |

## reservations

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| restaurant_id | integer   | not null              |
| people        | integer   | not null              |
| date          | date      | not null              |
| time          | time      | not null              |
| created_at    | timestamp | not null              |
| updated_at    | timestamp | not null              |

## reviews


| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| restaurant_id | integer   | not null              |
| stars         | integer   | not null              |
| review        | text      | not null              |
| created_at    | timestamp | not null              |
| updated_at    | timestamp | not null              |


## restaurant_settings

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| restaurant_id | integer   | not null, primary key |
| setting_id    | integer   | not null, primary key |

## settings

| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | not null, primary key |
| type        | varchar(50) | not null              |

## restaurant_cuisine

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| restaurant_id | integer   | not null, primary key |
| cuisine_id    | integer   | not null, primary key |

## cuisines

| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | not null, primary key |
| type        | varchar(50) | not null              |

