# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `Users`
* `GET /api/users` - returns all users
* `GET /api/users/:user_id` - returns user's page with playlists
* `POST /api/users` - sign up a user
* `GET /api/users/albums` - returns all liked albums
* `GET /api/users/songs` - returns all liked songs
* `GET /api/users/artists` - returns all liked artists
* `GET /api/users/playlists` - returns all liked playlists

### `Session`
* `POST api/login` - login a user
* `DELETE api/logout` - logout a user

### `Songs`
* `GET /api/songs` - returns all songs
* `GET /api/songs/:id` - returns a single song

### `Playlists`
* `GET /api/playlists/:playlist_id` - returns playlist show page
* `POST /api/playlists` - create a new playlist
* `DELETE /api/playlists/:playlist_id` - delete playlist

### `Artists`
* `GET /api/artists` - returns all artists
* `GET /api/artists/:artist_id` - return single artist

### `Albums`
* `GET /api/albums` - return all albums
* `GET /api/albums/:album_id` - return single album

### `Likes`
* `POST /api/albums/:album_id/likes` - like an album
* `DELETE /api/albums/:album_id/likes` - unlike an album
* `POST /api/songs/:song_id/likes` - like an song
* `DELETE /api/songs/:song_id/likes` - unlike an song
* `POST /api/playlists/:playlist_id/likes` - like an playlist
* `DELETE /api/playlists/:playlist_id/likes` - unlike an playlist
* `POST /api/artist/:artist_id/likes` - like an artist
* `DELETE /api/artist/:artist_id/likes` - unlike an artist