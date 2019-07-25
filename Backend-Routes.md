# HTML
* `GET /` - StaticPagesController#root
# API Endpoints
## users
* `GET /api/users` - returns all users information
* `GET /api/users/:id` - returns a specific users information
* `POST /api/users` - creates up a user
* `PATCH /api/users` - edits an existing users information
## session
* `POST /api/session` - sign in a user
* `DELETE /api/session` - logout a user
## posts
* `GET /api/posts` - returns all posts from users that current user is following
* `GET /api/users/:id/posts` - returns all posts from a specific user
* `GET /api/posts/:id` - returns a specific posts information
* `POST /api/posts/` - creates a new post
* `PATCH /api/posts/:id` - edits a specific post
* `DELETE /api/posts/:id` - deletes a specific post
## comments
* `POST /api/comments/:id` - creates a comment
* `DELETE /comments/:id` - removes a comment
## likes
* `POST /api/likes/:id` - likes a post
* `DELETE /api/likes/:id` - removes a like
## following
* `POST /api/follows/:id` - follows a user
* `DELETE /api/follows/:id` - unfollows a user