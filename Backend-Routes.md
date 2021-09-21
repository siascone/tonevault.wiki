## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` - returns user information for user profile
- `POST /api/users` - sings up a new user

### `tracks`
- `GET /api/tracks` - returns relevant tracks
- `GET /api/tracks/:id` - returns an individual track
- `POST /api/tracks` - creates a track
- `PATCH /api/tracks/:id` - updates a track
- `DELETE /api/tracks/:id` - removes a track

### `comments`
- `GET /api/comments` - returns relevant comments
- `GET /api/comments/:id` - returns an individual comment
- `POST /api/comments` - creates a comment
- `PATCH /api/comments/:id` - updates a comment
- `DELETE /api/comments/:id` - removes a comment

### `likes`
- `POST /api/likes` - creates a likes
- `DELETE /api/likes/:id` - removes a likes