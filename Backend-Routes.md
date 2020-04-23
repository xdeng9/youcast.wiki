HTML
----

-   `GET /` `StaticPagesController#root`

API Endpoints
-----------------------------------------------------------------------------------------

### `users`

-   `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
-   `POST /api/users` - sign up

### `session`

-   `POST /api/session` - log in
-   `DELETE /api/session` - log out

### `videos`

-   `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
-   `GET /api/videos/:id` - returns video
-   `POST /api/videos` - creates a video
-   `PATCH /api/videos/:id` - edit a video
-   `DELETE /api/videos/:id` - remove a video

### `likes`

-   `POST /api/videos/:video_id/likes` - like a video
-   `DELETE /api/videos/:video_id/likes` - unlike a video

### `comments`

-   `POST /api/videos/:video_id/comments` - comment on a video
-   `DELETE /api/videos/:video_id/comments` - remove comment on a video