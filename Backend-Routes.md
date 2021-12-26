# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `POST /api/users` - creates a new user account, returns that user's information
* `GET /api/users/:user_id` - returns a particular user's information
* `DELETE /api/users/:user_id` - deletes a user's account

### `session`

* `POST /api/session` - sign in user
* `DELETE /api/session` - sign out user

### `profiles`

* `GET /api/users/:id/profiles` - returns the current user's profiles
* `POST /api/users/:id/profiles` - creates a new profile, adding that profile to the user's page
* `PATCH /api/profiles/:profile_id` - edit profile information
* `GET /api/profiles/:profile_id` - returns a given profile's information
* `DELETE /api/profiles/:profile_id` - delete a particular profile

### `mylist`

* `GET /api/lists/:list_id` - show a given mylist
* `POST /api/lists/` - add a movie to a mylist
* `DELETE /api/lists/:list_id` - remove a movie from a mylist

### `movies`

* `GET /api/movies/` - returns a list of available titles to be displayed
* `GET /api/movies/:movie_id` - plays the selected movie
* `GET /api/movies/search` - custom search route using query string input by user
