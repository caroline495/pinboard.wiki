# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex` - allow backend to serve compiled frontend HTML

## API Endpoints

### `users`
* `GET /api/users` - return user information, including on pins and boards
* `POST /api/users` - sign up
### `session`
* `GET /api/session` - return current session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `pins`
* `GET /api/pins` - returns relevant pins for user or by other criteria 
* `GET /api/pins/:id` - return a specific pin
* `POST /api/pins` - create a new pin
* `PATCH /api/pins/:id` - edit a pin
* `DELETE /api/pins/:id` - delete a pin
### `boards`
* `GET /api/boards` - returns relevant boards for user or by other criteria 
* `GET /api/boards/:id` - return a specific board
* `POST /api/boards` - create a new board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - delete a board
### `follows`
* `POST /api/follows` - follow a user
* `DELETE /api/follows/:id` - unfollow a user