## HTML
GET / StaticPagesController#root

## API Endpoints

### `users`
* GET /api/users/:id - returns the user information of posted posts and for the User Search feature
* POST /api/users - sign up

### `session`
* POST /api/session - log in
* DELETE /api/session - log out

### `posts`
* GET /api/posts - returns relevant posts (filtered by data/params)
* GET /api/posts/:id - returns image
* POST /api/posts - creates an image
* PATCH /api/posts/:id - edits an image
* DELETE /api/posts/:id - removes an image

### `likes`
* POST /api/likes - likes an image
* DELETE /api/likes/:id - unlikes an image
* Note: likes does not include a GET route because we will have these routes render the api/posts/show.json.jbuilder view. See Sample State.

### `comments`
* POST /api/comments - comments on an image
* PATCH /api/comments/:comment_id - edits a comment on an image
* DELETE /api/comments/:comment_id - deletes a comment on an image

### `follows`
* POST /api/follows - follows an user
* DELETE /api/follow/:id - unfollows an user