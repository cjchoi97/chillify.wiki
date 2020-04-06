# Schema
## Users
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|username   | string  | not null, indexed, unique|
|email      | string  | not null, indexed, unique|
|preferred_name      | string  | not null|
|birth_date      | date  | not null|
|gender      | string  | not null|
|password_digest| string| not null|
|session_token|string|not null, unique, indexed|
|created_at|datetime|not null|
|updated_at|datetime| not null|
## Playlists
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|author_id  | integer  | not null, indexed, foreign key|
|private    | boolean | not null|
|name       | string  | not null, indexed|
|description| text    | |
|created_at |datetime |not null|
|updated_at |datetime | not null|
## Songs
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|artist_id  | integer | not null, foreign key|
|album_id   | integer | not null, foreign key|
|title      | string  | not null, indexed|
|created_at |datetime |not null|
|updated_at |datetime | not null|
## Artists
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|name       | string  | not null, indexed|
|created_at |datetime |not null|
|updated_at |datetime | not null|
## Albums
|column name|data type|details|
|-----------|---------|-------|
|id         |  integer| not null, primary key|
|title      | string  | not null, indexed|
|artist_id  | integer | not null, foreign key, indexed|
|created_at |datetime |not null|
|updated_at |datetime | not null|
## Playlistsongs
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|song_id    | integer | not null, foreign key, indexed|
|playlist_id| integer | not null, foreign key, indexed|
|created_at |datetime |not null|
|updated_at |datetime | not null|
## Likes
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|user_id    | integer | not null, foreign key, indexed|
|likeable_id| integer | not null, foreign key, indexed|
|likeable_type| string | not null|
|created_at |datetime |not null|
|updated_at |datetime | not null|

