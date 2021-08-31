# API Routes
## `posts`
* `GET` `api/posts/` - gets posts
* `GET` `api/post/:id` - gets one post
* `POST` `api/posts/` - creates post
* `PATCH` `api/posts/:id` - edits post
* `DELETE` `api/posts/:id` - deletes post
## 'users'
* `GET` `api/users/` - gets users per search params
* `POST` `api/users/` - creates new user
* `DELETE` `api/users/:id` - deletes user
* `PATCH` `api/users/:id` - edits user
## `connections`
* `POST` `api/connections/user_id` - creates connection with current user and user_id
* `DELETE` `api/connections/user_id` - removes connection with current user and user_id
## `comments`
* `GET` `api/comments/` - get a certain comment
* `POST` `api/comments/` - create comment under a post
* `PATCH` `api/comments/:id` - edit a certain comment
* `DELETE` `api/comments/:id` - remove comment
## `likes`
* `POST` `api/like` - create like association 
* `DELETE` `api/like/:id` - unlike 

***

certain `GET`s will be implemented on the state only, and do not need to access the database