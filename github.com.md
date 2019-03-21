
## Users

| Column name | Data Type    | Details                   |
| :---        |    :----     |          ---              |
| id          | integer      | not null, primary key     |
| username    | string       | not null, indexed, unique | 
| email       | string       | not null, indexed, unique |
| first_name  | string       | not null |
| last_name    | string       | not null | 
| portfolio_value | float    | not null |
| buying_power | float | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime| not null |

* index on username, email, session_token, unique: true
* user has one watchlist
* user has many transactions


## Assets

| Column name | Data Type    | Details                   |
| :---        |    :----     |          ---              |
| id          | integer      | not null, primary key     |
| name    | string       | not null, indexed | 
| symbol       | string       | not null, indexed, unique |
| description | string | 
| shares | integer |
| dividend_yield | float |
| last_price | float |
| percent_change | float | 
| today's_return | float |
| total_return | float | 

* index on name, symbol
* symbol, unique: true



