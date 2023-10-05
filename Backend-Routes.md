# Backend Routes

## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
- `POST /api/users` - sign up
- `PATCH /api/users/:id` - edit profile

### `session`
- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `events`
- `GET /api/events` - returns relevant events (filtered by data/params)
- `GET /api/events/:id` - returns event
- `POST /api/events` - creates an event
- `PATCH /api/events/:id` - edit an event
- `DELETE /api/event/:id` - remove an event

### `rsvps`
- `POST /api/rsvps` - rsvp an event
- `PATCH /api/rspvs/:id` - edit the status of a rsvp on an event

### `comments`
- `POST /api/comments` - comment on an event
- `PATCH /api/comments/:id` - edit a comment on an event
- `DELETE /api/comments/:id` - delete a comment on an event

### `socials`
- `POST /api/socials` - create a social link for user profile
- `PATCH /api/socials/:id` - edit a social link 
- `DELETE /api/socials/:id` - delete a social link 
