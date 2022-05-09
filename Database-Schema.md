
![Goodbois Database](https://user-images.githubusercontent.com/99137811/166343962-4e6644b4-bd28-476f-9022-cebb857c348a.png)


##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| fullName | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null, BINARY |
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
| small_dog_area | boolean | defaultValue: false |
| doggie_water_fountain | boolean | defaultValue: false |
| fully_fenced | boolean | defaultValue: false |
| park_size | boolean | defaultValue: false |
| parking_lot | boolean | defaultValue: false |
| waste_disposal | boolean | defaultValue: false |
| agility_equipment | boolean | defaultValue: false |
| shaded | boolean | defaultValue: false |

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
