# HTML Routes
* `GET` `/` - `StaticPagesController#root`
# API Routes
## `session`
* `POST` `api/session` - log in 
* `DELETE` `api/session` - log out
## `posts`
* `GET` `api/posts/` - gets most recent posts from followers
* `GET` `api/post/:id` - gets one post and comments
* `POST` `api/posts/` - creates post
* `PATCH` `api/posts/:id` - edits post
* `DELETE` `api/posts/:id` - deletes post
## 'users'
* `GET` `api/users/:id` - gets a certain user's info
* `GET` `api/users/:id/connections` - gets connected profiles of user_id
* `GET` `api/users/search` - gets users per search params
* `POST` `api/users/` - creates new user
* `DELETE` `api/users/:id` - deletes user
* `PATCH` `api/users/:id` - edits user
## `connections`
* `POST` `api/connections/user_id` - creates connection with current user and user_id
* `DELETE` `api/connections/user_id` - removes connection with current user and user_id
## `comments`
* `POST` `api/comments/` - create comment under a post
* `PATCH` `api/comments/:id` - edit a certain comment
* `DELETE` `api/comments/:id` - remove comment
## `likes`
* `POST` `api/posts/:id/like` - create like association with posts
* `POST` `api/comments/:id/like` - create like association with comments
* `DELETE` `api/like/:id` - unlike 

***

certain `GET`s will be implemented on the state only, and do not need to access the database