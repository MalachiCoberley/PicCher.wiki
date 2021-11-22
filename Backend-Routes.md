
## HTML
* `GET /` StaticPagesController#root
## API Endpoints
### `Sesssion`
* `POST /api/session` - login
* `DELETE /api/session` - logout
### `Users`
* `POST /api/users` - create user
* `PATCH /api/users` - update user profile
* `GET /api/users/:id` - view user profile and posts
### `Posts`
* `POST /api/posts` - create post
* `POST /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - delete a post
### `Follows`
* `POST /api/follows` - follow user
* `DELETE /api/follows/:id` - unfollow user


