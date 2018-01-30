### Users
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
name | string | required, indexed
session_token | string | required, indexed
password_digest | string | required
email | string | required
img_url | string |


### Artists
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
name | string | required, indexed
description | text |
genre | string |
img_url | string |

### Albums
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
title | string | required, indexed
description | text |
genre | string |
duration | integer | required
year | integer | required
artist_id | integer | required
img_url | string |

### Songs
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
title | string | required, indexed
link | string | required
duration | integer | required
album_id | integer | required

### Playlists
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
title | string | required, indexed
description | text | 
genre | string |
duration | integer |
user_id | integer | required
img_url | string |

### Playlist Follows
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
playlist_id | required, indexed
user_id | required, indexed

### Playlist Songs
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
playlist_id | required, indexed
song_id | required, indexed

### Friend Lists
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
owner_id | required, indexed

### Friend Additions
Column | Data Type | Details |
---| ---| ---|
id | integer | required, primary key
friend_list_id | required, indexed
user_id | required, indexed



