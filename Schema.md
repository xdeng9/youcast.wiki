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
| view_count       | integer       | not null |
| creator_id       | integer       | not null, indexed, foreign key |
| created_at       | datetime      | not null |
| updated_at       | datetime      | not null |
* creator_id references users

## `comments`
| column name      | data type     | details  |
| -------------    |:-------------:| --------:|
| id               | integer       | not null, primary key |
| body             | string        | not null |
| video_id         | integer       | not null, indexed, foreign key |
| author_id        | integer       | not null, foreign key |
| created_at       | datetime      | not null |
| updated_at       | datetime      | not null |
* video_id references videos
* author_id reference users

## `likes`
| column name      | data type     | details  |
| -------------    |:-------------:| --------:|
| id               | integer       | not null, primary key |
| user_id          | integer       | not null, indexed, foreign key |
| video_id         | integer       | not null, indexed, foreign key |
| created_at       | datetime      | not null |
| updated_at       | datetime      | not null |
* user_id references users
* video_id references videos