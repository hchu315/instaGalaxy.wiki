## `users`

`column name` | `data type` | `details`
------------|-----------|---------
id          | integer   | not null, primary key
username    | string    | not null, indexed
email       | string    | not null
full_name   | string    |
bio         | text      |
password_digest | string | not null
session_token   | string | not null, indexed
created_at      | datetime | not null
updated_at      | datetime | not null

* index on `username`, unique: true
* index on `session_token`, unique: true

## `likes`

`column name` | `data type` | `details`
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
post_id     | integer   | not null, indexed, foreign key
created_at  | datetime  | not null
updated_at  | datetime  | not null

* `user_id` references `users`
* `post_id` references `posts`
* index on `[user_id, post_id]`, unique: true
* index on `post_id`

## `posts`

`column name` | `data type` | `details`
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
post_caption| text      |
created_at  | datetime  | not null
updated_at  | datetime  | not null

* `user_id` references `users`
* index on `user_id`

## `comments`

`column name` | `data type` | `details`
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
body        | text      | not null
created_at  | datetime  | not null
updated_at  | datetime  | not null

* `user_id` references `users`
* index on `user_id`

## `follows`

`column name` | `data type` | `details`
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
follower_id | integer   | not null, indexed, foreign key
created_at  | datetime  | not null
updated_at  | datetime  | not null

* `user_id` references `users`
* `follower_id` references `users`
* index on `[user_id, follower_id]`, unique: true
* index on `follower_id`

**_BONUS SECTION:_**
## `stories`

`column name` | `data type` | `details`
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
video_url   | string    | not null, indexed
file_size   | integer   | not null
created_at  | datetime  | not null
updated_at  | datetime  | not null

* `user_id` references `users`
* index on `user_id`
* index on `video_url`