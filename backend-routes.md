# Backend Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users
* GET /api/users/:id
* POST /api/users

### posts
* GET /api/posts
* GET /api/posts/:id
* POST /api/posts
* PATCH /api/posts/:id
* DELETE /api/posts/:id

### friends????
   needs some deeper planning

### comments
* GET /api/posts/:post_id/comments
* GET /api/posts/:post_id/comments/:comment_id
* POST /api/posts/:post_id/comments
* PATCH /api/posts/:post_id/comments/:comment_id
* DELETE /api/posts/:post_id/comments/:comment_id
### likes
* GET /api/posts/likes
