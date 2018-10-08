# Database Schema

## `users`

| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`      | integer | not null, primary key |
| `username`     | string      |  not null, unique, indexed |
| `email` | string | not null, unique
| `password_digest` | string      |    not null |
| `session_token` | string | not null, unique, indexed
| `created_at` | datetime | not null
| `updated at ` | datetime | not null

+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `stocks`

| column name        | data type          | details  |
| ------------- |:-------------:| :-----|
| `id`      | integer | not null, primary key |
`user_id` | integer | 
`company name` | string| not null, unique 
`ticker symbol` | string| not null, unique, indexed 
`description` | text | not null

+ `user_id` references users
+ index on `ticker symbol, unique: true`
+ index on `user_id`