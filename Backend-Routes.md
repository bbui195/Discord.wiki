# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns list of users that has direct messages with logged in user
+ `GET /api/users/:user_id` - returns information shown on user profile
+ `POST /api/users` - sign up
+ `PATCH /api/users/:user_id` - edit user settings

### `friends`
+ `GET /api/friends` - returns list of current user's friends
+ `POST /api/friends` - send/accept friend request
+ `DELETE /api/friends/:user_id` - remove friend/reject friend request

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - returns list of servers the user is in
+ `GET /api/servers/:id` - returns server information including a list of channels in the server
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:id` - update a server
+ `DELETE /api/servers/:id` - delete a server
+ `GET /api/servers/browse/all` - returns list of all public servers the user is not in
+ `POST /api/servers/join/:id` - join a server
+ `DELETE /api/servers/leave/:id` - leave a server

### `channels`
+ `GET /api/channels/:channel_id` - returns channel information
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:channel_id` - update a channel
+ `DELETE /api/channels/:channel_id` - delete a channel

### `messages`
+ `GET /api/messages/:user_id` - returns all direct messages between the current user and user with user_id id
+ `POST /api/messages` - creates a message
+ `PATCH /api/messages/:message_id` - edit a message
+ `DELETE /api/messages/:message_id` - delete a message