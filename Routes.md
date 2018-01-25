# Frontend Routes
* `/login`
* `/signup`
* `/browse`
* `/browse/featured`
* `/browse/genres`
* `/users/:userId`
* `/users/:userId/playlists`
* `/users/playlist/:playlistId`
* `/browse/albums`
* `/browse/albums/:albumId`
* `/browse/artists`
* `/browse/artists/:artistId`
* `/browse/artists/:artistId/albums`
* `/browse/songs`


# API Endpoints

### Users
* `GET /api/users`
* `GET /api/users/:userId`
* `POST /api/users`

### Playlists
* `GET /api/users/:userId/playlists`
* `GET /api/playlists/:playlistId`
* `POST /api/playlists`

### Artists
* `GET /api/artists`
* `GET /api/artists/:artistId`

### Albums
* `GET /api/albums/`
* `GET /api/artists/:artistId/albums`
* `GET /api/albums/:albumId`

### Songs
* `GET /api/albums/:albumId/songs`
* `GET /api/songs`
* `GET /api/songs/:songId`
* `GET /api/playlists/:playlistId/songs`
