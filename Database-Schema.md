
![Goodbois Database](https://user-images.githubusercontent.com/99137811/166343962-4e6644b4-bd28-476f-9022-cebb857c348a.png)


##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | int | not null, primary key |
| full name | string | not null
| email | string | not null
| password | string | not null

## `parks list`

| column name | data type | details |
| ------- | --- | --- |
| id | int | not null, primary key |
| user_id | int 
| parks_id | int
| visited | boolean

## `parks`

| column name | data type | details |
| ------- | --- | --- |
| id | int | not null, primary key |
| name | string | not null |
| city | string | not null |
| state | string | not null |
| description | text | not null |
| small_dog_area | boolean
| doggie_water_fountain | boolean
| fully_fenced | boolean
| park_size | boolean
| parking_lot | boolean
| waste_disposal | boolean
| agility_equipment | boolean
| shaded | boolean

## `reviews`

| column name | data type | details |
| ------- | --- | --- |
| id | int | not null, primary key |
| title | string | not null |
| body | text | not null |
| rating | int | not null |
| user_id | int 
| parks_id | int
