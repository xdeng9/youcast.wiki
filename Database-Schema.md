## `users`

| column name      | data type     | details  |
| -------------    |:-------------:| --------:|
| id               | integer       | not null, primary key|
| username         | string        | not null, unique, indexed|
| email            | string        | not null, unique, indexed|
| password_digest  | string        | not null                 |
| session_token    | string        | not null, unique, indexed|
| created_at       | datetime      | not null|
| updated_at       | datetime      | not null|

## `videos`
| column name      | data type     | details  |
| -------------    |:-------------:| --------:|
| id               | integer       | not null, primary key|
| title            | string        | not null |
| duration         | integer       | not null |
| description      | string        | not null |
| author_id        | integer       | not null, foreign key |
| created_at       | datetime      | not null |
| updated_at       | datetime      | not null |
* author_id references users

## `comments`