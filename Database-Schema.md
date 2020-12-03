**Users Table**
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| cash_balance    | float     | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |



**Coins Table**
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary_key     |
| symbol      | string    | not null, indexed         |
| name        | string    | not null, indexed, unique |
| price       | float     | not null                  |
| description | text      | not null                  |
| market_cap  | float     | not null                  |
| volume      | float     | not null                  |
| high        | float     | not null                  |
| low         | float     | not null                  |



**Orders Table**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| amount      | float     | not null                       |
| sales_price | float     | not null                       |
| user_id     | integer   | not null, indexed, foreign_key |
| coin_id     | integer   | not null, indexed, foreign_key |
| wallet_id   | string    | not null, indexed, foreign_key |


**Wallets**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| coin_id     | integer   | not null, indexed     |
| user_id     | integer   | not null, indexed     |
| total_value | float     | null                  |
| coin_symbol | string    | not null              |

