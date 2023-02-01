# Backend Routes

## HTML
- `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` - returns user information/profile
- `POST /api/users` - sign up
- `DELETE /api/users` - delete user

### `session`
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `songs`
- `GET /api/songs/:song_id` - returns searched song (filtered by data/params)

### `artists`
- `GET /api/artists/:artist_id` - returns artist name (filtered by data/params)

### `playlists`
- `GET /api/playlists` - returns playlist
- `POST /api/playlists` - create a playlist
- `PATCH /api/playlists` - add song to playlist
- `DELETE /api/playlists/:id` - remove song from playlist
- `DELETE /api/playlists` - delete playlist

### `albums`
- `GET /api/songs/:song_id/albums` - returns album that song belongs to
