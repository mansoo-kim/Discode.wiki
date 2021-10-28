## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
- `GET /api/users/:id` - returns user's information and user's friends
- `POST /api/users` - creates user
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out
### `conversations`
- `GET /api/conversations` - returns all conversations
- `GET /api/conversations/:id` - returns conversation and list of users in this conversation
- `GET /api/conversations/:conversation_id/messages` - returns messages
- `POST /api/conversations` - creates conversation
- `PATCH /api/conversations/:id` - edits conversation
- `DELETE /api/conversations/:id` - deletes conversation
### `servers`
- `GET /api/servers` - returns all servers
- `GET /api/servers/:id` - returns server and list of channels in this server
- `POST /api/servers` - creates server
- `PATCH /api/servers/:id` - edits server
- `DELETE /api/servers/:id` - deletes server
### `channels`
- `GET /api/channels/:id` - returns channel and list of users in this channel
- `GET /api/channels/:channel_id/messages` - returns messages
- `POST /api/channels` - creates channel
- `PATCH /api/channels/:id` - edits channel
- `DELETE /api/channels/:id` - deletes channel
### `messages`
- `POST /api/messages` - creates message
- `PATCH /api/messages/:id` - edits message
- `DELETE /api/messages/:id` - deletes message
