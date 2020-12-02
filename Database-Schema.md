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

**Orders Table**
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| amount      | float     | not null                       |
| sales_price | integer   | not null                       |
| user_id     | integer   | not null, indexed, foreign_key |
| coin_id     | integer   | not null, indexed, foreign_key |



> `{`
> 	`entities: {`
>     `users: {`
>       `1: {`
>         `id: 3,`
>         `name: 'Andy'`
>       `}`
>     `},`
>     `coins: {`
>       `1: {`
>         `id: 1,`
>         `name: "Bitcoin",`
>         `price: 20000,`
>         `market_cap: 600000000000`
>       `},`
>     `},`
>     `orders: {`
>       `1: {`
>         `id: 1,`
>         `amount: 3.5,`
>         `sales_price: 16000`
>         `user_id: 3,`
>         `coin_id: 4`
>       `}`
>     `}`
> 	`},`
> 	`session: {`
> 		`currentUser: 1`
> 	`},`
> 	`ui: {`
> 		`modalOpen: true`
> 	`},`
> 	`errors: {`
> 		`userErrors: [],`
> 		`sessionErrors: [],`
> 		`postErrors: []`
> 	`}`
> `}`
***
