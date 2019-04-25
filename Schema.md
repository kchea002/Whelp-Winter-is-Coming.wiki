USERS TABLE

| Column name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

Index on username, unique: true

Index on session_token, unique: true

Index on email, unique: true

REVIEWS TABLE

| Column name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign_key |
| body        | string    | not null, indexed, unique      |
| rating      | integer   | not null                       |
| created_at  | datetime  | not null                       |

author_id references users

FOLLOWERS JOIN TABLE

| Column name | Data Type | Details                         |
|-------------|-----------|---------------------------------|
| follower_id | integer   | not null, foreign_key, indexed  |
| followed_id | integer   | not null, foreign_key, indexed  |

follower_id references users

followed_id references users

PHOTOS TABLE

| Column name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign_key |
| photo_url   | string    | not null                       |
| business_id | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

author_id references users

business_id references businesses

BUSINESSES PAGE TABLE

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| location_id | integer   | not null, foreign_key |
| photo_id    | integer   | not null, foreign_key |
| name        | string    | not null              |

photo_id references photos

location_id references locations(cities) 

LOCATION TABLE

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |


