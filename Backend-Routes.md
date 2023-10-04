# Backend Routes

## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
- `POST /api/users` - sign up

### `session`
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `events`
- `GET /api/events` - returns relevant events (filtered by data/params)
- `GET /api/events/:id` - returns event
- `GET /api/events/:id/rsvps` - returns list of all rsvps
- `GET /api/events/:id/comments` - returns list of all comments
- `POST /api/events` - creates an event
- `PATCH /api/events/:id` - edit an event
- `DELETE /api/event/:id` - remove an event

### `rsvps`
- `POST /api/rsvps` - rsvp an event
- `PATCH /api/rspvs/:id` - edit the status of a rsvp on an event

### `comments`
- `POST /api/comments` - comment on an event
- `PATCH /api/comments/:id` - edit a comment on an event