# Backend Routes

## Page Endpoints 
* `GET /` - serves up root page to client

## API Endpoints
### `users`
* `GET /api/users` - returns non-sensitive users' information (filtered by `data`/`params`)
* `GET /api/users/:id` - returns user information of specific user
* `PATCH /api/users/:id` - edit user information of specific user
* `POST /api/users` - signs up a new user

### `session`
* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user

### `friend_requests`
* `GET /api/users/:id/friend_requests` - gets all of user's incoming and outgoing friendships
* `POST /api/friend_requests` - sends a new friend request
* `DELETE /api/friend_requests` - deletes an existing friend request

### `friendships`
* `POST /api/friendships` - establishes friendship
* `DELETE /api/friendships` - delete friendship

### `friends`
* `GET /api/users/:id/friends` - gets user's friends (filtered by `data`/`params`)

### `posts`
* `GET /api/users/:id/posts` - return all posts of a specific user
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - delete a post

### `comments`
* `GET /api/posts/:id/comments` - return all comments of a specific post
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a coomment

### `newsfeed`
* `GET /api/users/:id/newsfeed` - gets current user's newsfeed posts

### `likes`
* `POST /api/likes` - like a post/comment
* `DELETE /api/likes` unlike a post/comment

### `genders`
* `GET /api/genders` - gets list of gender options

### `relationship_statuses`
* `GET /api/relationship_statuses` - gets list of relationship status options
