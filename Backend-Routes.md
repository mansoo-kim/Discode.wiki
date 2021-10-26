## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
- `GET /api/users/:id` - returns user's information
- `POST /api/users` - creates user
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `conversations`

### `servers`
- `GET /api/servers` - returns all servers
- `GET /api/servers/:id` - returns server
- `POST /api/servers` - creates server
- `PATCH /api/servers/:id` - edits server
- `DELETE /api/servers/:id` - deletes server
### `channels`
- `GET /api/servers/:id/channels` - returns all channels in a server
- `GET /api/channels/:id` - returns channel
- `POST /api/channels` - creates channel
- `PATCH /api/channels/:id` - edits channel
- `DELETE /api/channels/:id` - deletes channel
### `messages`

### `friendships`