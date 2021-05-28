# Database Schema

## `users`

| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key | 
| email | string | not null, indexed, unique |
| username | string | indexed, unique |
| session_token | string | not null, indexed, unique |
| password_digest | string | not null |
| first_name | string | not null |
| last_name | string | not null |
| birthdate | date | not null |
| gender_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `gender_id` references `genders`
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `username`

## `genders`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| label | string | not null, unique |
| parent_id | integer | indexed, foreign key |
* `parent_id` references `genders`
* index on `parent_id`

## `profiles`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| current_city | string | |
| hometown | string | |
| relationship_status_id | integer | indexed, foreign key |
| user_id | integer | not null, indexed, unique, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `relationship_status_id` references `relationship_statuses`
* `user_id` references `users`
* index on `relationship_status`
* index on `user_id, unique: true`

## `relationship_statuses`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| label | string | not null |

## `friendships`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| friend_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `user_id` references `users`
* `friend_id` references `users`
* index on `user_id`
* index on `friend_id`

## `friend_requests`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| requester_id | integer | not null, indexed, foreign key |
| receiver_id | integer | not null, indexed, foreign key |
| friend_request_status_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `requester_id` references `users`
* `receiver_id` references `users`
* `friend_request_status_id` references `friend_request_statuses`
* index on `[requester_id, receiver_id], unique: true`

## `friend_request_statuses`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| value | integer | not null, indexed, unique |
* index on `value, unique: true`

## `posts`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| author_id | integer | not null, indexed, foreign key |
| wall_id | integer | not null, indexed, foreign key |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `author_id` references `users`
* `wall_id` references `users`
* index on `author_id`
* index on `wall_id`

## `comments`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| author_id | integer | not null, indexed, foreign key |
| post_id | integer | not null, indexed, foreign key |
| parent_id | integer | not null, indexed, foreign key |
| body | text | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `author_id` references `users`
* `post_id` references `posts`
* `parent_id` references `comments`
* index on `author_id`
* index on `post_id`
* index on `parent_id`

## `likes`
| column name | data type | details |
| :---------- | :-------: | ------: |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| likeable_id | integer | not null, foreign key |
| likeable_type | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `user_id` references `users`
* `likeable_id` references `likeable_type` tables (`posts`, `comments`)
* index on `[likeable_type, likeable_id]`
* index on `[user_id, likeable_type, likeable_id], unique: true`
