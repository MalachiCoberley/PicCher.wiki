# Postgres Database Schema

## `users`
|  Column Name | Data Type  |  Details |
|---|---|---|
| `id` | integer  | not null, primary key  |
| `username`  |  string | not null, indexed, unique  |
| `email` | string | not null, indexed, unique |
| `city` | string |  |
| `country` | string |  |
| `about` | string |  |
| `password_digest`  | string | not null |
| `session_token`  | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`
|  Column Name | Data Type  |  Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | string |  |
| `location` | string |  |
| `date_taken` | string |  |
| `author_id` | integer| not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `users`
* index on `author_id`

## `follows`
|  Column Name | Data Type  |  Details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key, indexed |
| `follower_id` | integer | not null, foreign key, indexed, unique(per user_id) |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `user_id`
* index on `follower_id`
* unique follower_id constraint per user_id
