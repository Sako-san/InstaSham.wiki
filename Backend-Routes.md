# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information in bulk
+ `GET /api/users/:id` - returns a single user's information 
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - returns post
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `comments`
+ `GET /api/posts/:post_id/comments` - returns relevant post's comments (filtered by `data`/`params`)
+ `POST /api/posts/:post_id/comments` - creates a post comment
+ `PATCH /api/posts/:post_id/comments` - edit a comment
+ `DELETE /api/posts/:post_id/comments` - remove a comment

### `likes`
+ `POST /api/posts/:post_id/likes` - like a post
+ `DELETE /api/posts/:post_id/likes` - unlike a post