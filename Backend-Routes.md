# Backend Routes

## HTML
- `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` - returns user information/profile
- `POST /api/users` - sign up

### `session`
- `GET /api/session` - returns current user
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `songs`
- `GET /api/songs/:id` - returns specific song (filtered by data/params)

### `artists`
- `GET /api/artists` - returns artists (filtered by data/params)
- `GET /api/artists/:id` - returns specific artist

### `playlists`
- `GET /api/playlists/:id` - returns specific playlist (filtered by data/params)
- `POST /api/playlists` - creates a playlist
- `PATCH /api/playlists/:id` - edits a playlist
- `DELETE /api/playlists/:id` - deletes specific playlist

### `albums`
- `GET /api/albums/:id` - returns specific album (filtered by data/params)
