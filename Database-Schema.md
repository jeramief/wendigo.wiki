# Database Schema

![image](https://github.com/jeramief/DriveSphere/assets/109633173/43c88d25-bfc1-4e3b-b4b2-27b85d036c26)

## `Users`

| column name   | data type | details                          |
|---------------|-----------|----------------------------------|
| id            | integer   | not null, primary key            |
| first_name    | string    | string(50), not null             |
| last_name     | string    | string(50), not null             |
| email         | string    | string(50), not null, unique     |
| state         | string    | string(2), not null              |
| password      | string    | string(255), not null            |
| created_at    | datetime  | not null                         |
| updated_at    | datetime  | not null                         |


## `Vehicle`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| sold         | boolean   | not null              |
| for_sell     | boolean   | not null              |
| make         | string    | string(20), not null  |
| model        | string    | string(20), not null  |
| trim         | string    | string(20), not null  |
| price        | integer   | not null              |
| mpg          | integer   | not null              |
| transmission | string    | string(20), not null  |
| engine       | string    | string(20), not null  |
| fuel         | string    | string(20), not null  |
| drivetrain   | string    | string(20), not null  |
| color        | string    | string(50), not null  |
| vin          | string    | string(17), not null  |
| image        | string    | string(100), not null |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |


## `Review`

| column name    | data type | details                  |
|----------------|-----------|--------------------------|
| id             | integer   | not null, primary key    |
| user_id        | integer   | not null, foreign key    |
| vehicle_id     | integer   | not null, foreign key    |
| vehicle        | string    | string(100), not null    |
| comment        | string    | string(100), not null    |
| verified_owner | boolean   | not null                 |
| user_state     | string    | string(2), not null      |
| created_at     | datetime  | not null                 |
| updated_at     | datetime  | not null                 |


## `Wishlist`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| vehicle_id   | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |


## `PurchaseInformation`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| user_id           | integer   | not null, foreign key |
| friends_expense_id| integer   | foreign key           |
| group_expense_id  | integer   | foreign key           |
| comment           | string    | not null, string(200) |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |


## BONUS

![image](https://github.com/OrangeTabia/Python-Project/assets/131227932/9eb8aded-b63c-4bd6-87a8-6dd8427687b1)


## `Groups`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| creator_id  | integer   | not null, foreign key |
| name        | string    | string(100), not null |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `Group Memberships`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| group_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `Group Expenses`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| group_id    | integer   | not null, foreign key     |
| description | string    | string(200), not null     |
| amount      | integer   | not null                  |
| settled     | boolean   | not null, default = False |
| expense_date| date      | not null                  |
| notes       | string    | string(200)               |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


## `Group Expense Memberships`
| column name      | data type | details                 |
|------------------|-----------|-------------------------|
| id               | integer   | not null, primary key   |
| user_id          | integer   | not null, foreign key   |
| group_expense_id | integer   | not null, foreign key   |
| is_receiving     | boolean   | not null, default = True|
| amount           | integer   | not null                |
| created_at       | datetime  | not null                |
| updated_at       | datetime  | not null                |
