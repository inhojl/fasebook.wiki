# Backend Routes

## HTML
* `GET /` StaticPagesController#root

## API Endpoints
### `users`
* `GET /api/users` - returns users' information (filtered by `data`/`params`)
* `GET /api/users/:id` - returns user information of specific user
* `PATCH /api/users/:id` - edit user information of specific user
* `POST /api/users` - signs up a new user

### `session`
* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user

### `friend_requests`
* `POST /api/friend_requests` - sends a new friend request
* `DELETE /api/friend_requests` - deletes an existing friend request

### `friendships`
* `POST /api/friendships` - establishes friendship
* `DELETE /api/friendships` - delete friendship

### `friends`
* `GET /api/users/:id/friends` - gets user's friends (filtered by `data`/`params`)

### `likes`
* `POST /api/likes` - like a post/comment
* `DELETE /api/likes/:id` unlike a post/comment

### `genders`
* `GET /api/genders` - gets list of gender options

### `relationship_statuses`
* `GET /api/relationship_statuses` - gets list of relationship status options
