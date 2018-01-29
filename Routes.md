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
* `GET /api/users/:userId`
* `POST /api/users`

### Sessions
* `POST /api/sessions`
* `DELETE /api/sessions`

### Playlists
* `GET /api/users/:userId/playlists`
* `GET /api/playlists/:playlistId`
* `POST /api/playlists`
* `DELETE /api/playlists/:playlistId`
* `PATCH /api/playlists/:playlistId`

### Playlist Follows
* `POST /api/playlistfollows`
* `DELETE /api/playlistfollows/:followId`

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

### Search
* `GET /api/search/?query=<query_string>`

### Friend Addition
* `POST /api/friendadditions`
* `DELETE /api/friendadditions/:friendadditionId`

### Friend List
* `GET /api/friendlists/:friendlistId`
* `POST /api/friendlists`
* `DELETE /api/friendlists/:friendlistId`
* `PATCH /api/friendlists/:friendlistId`

