# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - creates a new user account, returns that user's information
* `GET /api/users/:id` - returns a particular user's information
* `DELETE /api/users/:id` - deletes a user's account

### `session`

* `POST /api/session` - sign in user
* `DELETE /api/session` - sign out user

### `profiles`

* `GET /api/users/:id/profiles` - returns the current user's profiles
* `POST /api/users/:id/profiles` - creates a new profile, adding that profile to the user's page
* `PATCH /api/profiles/:id` - edit profile information
* `GET /api/profiles/:id` - returns a given profile's information, including their 'mylist' data
* `DELETE /api/profiles/:id` - delete a particular profile

### `mylist`

* `POST /api/lists/` - add a movie to a mylist
* `DELETE /api/lists/:id` - remove a movie from a mylist

### `movies`

* `GET /api/movies/` - returns a list of available titles to be displayed
* `GET /api/movies/:id` - plays the selected movie
* `GET /api/movies/search` - custom search route using query string input by user
