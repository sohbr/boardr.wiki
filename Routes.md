## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* POST: /api/users - sign up

* GET: /api/users/:user_id/ - returns user photo index
* POST: /api/users/:user_id/photos - creates photo
* PATCH: /api/users/:user_id/photos/:photo_id - edits photo

### session
* POST: /api/session - log in
* DELETE: /api/session - log out

### photos
* GET: /api/photos/:id - returns photo show page
