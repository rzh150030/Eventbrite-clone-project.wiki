## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
|id           |integer    |not null, primary key      |
|username           |string    |not null, unique      |
|email           |string    |not null, unique      |
|hashedPassword           |binary    |not null      |
|created_at           |datetime    |not null     |
|updated_at           |datetime    |not null      |

## `registrations`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
|id           |integer    |not null, primary key      |
|career_fair_id           |integer    |not nul, foreign key     |
|user_id           |integer    |not null, foreign key    |
|created_at           |datetime    |not null     |
|updated_at           |datetime    |not null      |

## `Career_fairs`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
|id           |integer    |not null, primary key      |
|host_id           |integer    |not null, foreign key     |
|venue_id           |integer    |not null, foreign key      |
|name           |string    |not null      |
|date           |date    |not null      |
|capacity           |integer    |not null     |
|created_at           |datetime    |not null     |
|updated_at           |datetime    |not null      |
