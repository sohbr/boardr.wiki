## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* POST:   /api/users - sign up
* GET:   /api/users/:user_id/ - returns user photo index
  
  #### photos
  * POST:   /api/users/:user_id/photos - creates photo
  * PATCH:   /api/users/:user_id/photos/:photo_id - edits photo
  * DELETE:   /api/users/:user_id/photos/:photo_id - delete photo

  #### albums
  * GET:   /api/users/:user_id/albums - returns user album index
  * POST:   /api/users/:user_id/albums - creates album
  * GET:   /api/users/:user_id/albums/album_id - returns album show page

### session
* POST:   /api/session - log in
* DELETE:   /api/session - log out

### photos
* GET:   /api/photos/:id - returns photo show page

### tags
* GET:   /api/tags - tags search
* POST:   /api/tags
* DELETE:   /api/tags

******

## Frontend Routes
* /login
* /signup
* /explore - explore feed, homepage
* /users/:user_id - photo index
* /users/:user_id/albums - album index
* /users/:user_id/albums/:album_id - album show
* /search - tags search

