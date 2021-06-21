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
