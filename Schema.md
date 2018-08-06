Users:

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| name            | string    | not null              |
| username        | string    | not null, unique      |
| img_url         | string    | not null              |
| password_digest | string    | not null              |
| session_token   | string    | not null, unique      |

Index: username, session_token, unique

Song:

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| title          | string    | not null              |
| artist         | string    | not null              |
| album_id       | integer   | null                  |

Albums:

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| title          | string    | not null              |
| artist         | string    | not null              |

Playlist:

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |

PlaylistSongs:

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| playlist_id | integer   | not null              |
| song_id     | integer   | not null              |

Followers:

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| playlist_id | integer   | not null              |
| user_id     | integer   | not null              |
