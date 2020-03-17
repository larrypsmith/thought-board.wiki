# Backend Routes

### users
* `GET /api/users/:userId` - routes to user show page which will list their boards
* `POST /api/users` - sign up

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### boards
* `GET /api/boards/:id` - returns a board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - remove a board

### images
* `POST /api/images` - creates an image
* `PATCH /api/images/:id` - edit an image
* `DELETE /api/images/:id` - remove an image