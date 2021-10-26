## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
- `GET /api/users/:id` - returns user's information
- `POST /api/users` - creates user
- `GET /api/users/:id/friends` - return user's friends' information
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `conversations`
- `GET /api/conversations/:id` - returns conversation
- `POST /api/conversations` - creates conversation
- `PATCH /api/conversations/:id` - edits conversation
- `DELETE /api/conversations/:id` - deletes conversation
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
- `GET /api/conversations/:id/messages` - returns all messages in a conversation
- `GET /api/channels/:id/messages` - returns all messages in a channel
- `GET /api/messages/:id` - returns message
- `POST /api/messages` - creates message
- `PATCH /api/messages/:id` - edits message
- `DELETE /api/messages/:id` - deletes message
