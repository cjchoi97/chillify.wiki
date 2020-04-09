# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `Users`
* `GET /api/users` - returns all users
* `GET /api/users/:user_id` - returns user's page with playlists
* `POST /api/users` - sign up a user

### `Session`
* `POST api/login` - login a user
* `DELETE api/logout` - logout a user

### `Songs`
* `GET /api/songs` - returns all songs

### `Playlists`
* `GET /api/playlists/` - returns all playlists
* `GET /api/playlists/:playlist_id` - returns playlist show page
* `PATCH /api/playlists/:playlist_id` - update a playlist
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