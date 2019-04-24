Welcome to the Yelp-Winter-Is-Coming wiki!
| Column name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null              |
| email           | string    | not null              |
| password_digest | string    | not null              |
| session_token   | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |