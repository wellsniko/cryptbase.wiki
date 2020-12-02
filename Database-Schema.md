**Users Table**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |


**Coins Table**
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| price       | integer   | not null                  |
| market_cap  | integer   | not null                  |


**Orders Table(joins)**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| amount      | float     | not null                       |
| sales_price | integer   | not null                       |
| user_id     | integer   | not null, indexed, foreign_key |
| coin_id     | integer   | not null, indexed, foreign_key |



