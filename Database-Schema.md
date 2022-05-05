
![Goodbois Database](https://user-images.githubusercontent.com/99137811/166343962-4e6644b4-bd28-476f-9022-cebb857c348a.png)


##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| full name | string | not null |
| email | string | not null, unique |
| password | string | not null |
| created_at | date | not null |

* index on `email, unique: true`

## `parks_list`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| parks_id | integer | not null, foreign key |
| visited | boolean | not null |

* `user_id` references `Users` table
* `parks_id` references `Parks` table

## `parks`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| city | string | not null |
| state | string | not null |
| description | text | not null |
| small_dog_area | boolean |
| doggie_water_fountain | boolean | 
| fully_fenced | boolean | 
| park_size | boolean | 
| parking_lot | boolean | 
| waste_disposal | boolean |
| agility_equipment | boolean |
| shaded | boolean |

## `reviews`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null |
| body | text | not null |
| rating | integer | not null |
| user_id | integer | not null, foreign key |
| parks_id | integer | not null, foreign key |

* `user_id` references `Users` table
* `parks_id` references `Parks` table
