users
GET /api/users - returns the user information for the User Search feature
POST /api/users - sign up

songs
GET /api/song/:id
POST /api/song
PATCH /api/song/:id
DELETE /api/song/:id

comments
GET /api/comment/:id
POST /api/comment
DELETE /api/comment/:id

annotations
GET /api/annotation/:id
POST /api/annotation
PATCH /api/annotation/:id
DELETE /api/annotation/:id

comment_likes
POST /api/comment_likes
DELETE /api/comment_likes

annotation_likes
POST /api/annotation_likes
DELETE /api/annotation_likes

artists
GET /api/artists - returns relevant artist (filtered by data/params)
GET /api/artist/:id - returns artist
POST /api/artist - creates a artist
PATCH /api/artist/:id - edit a artist
DELETE /api/artist/:id - remove a artist