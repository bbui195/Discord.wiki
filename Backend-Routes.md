# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns list of users that has direct messages with logged in user
+ `GET /api/users/:userId` - returns information shown on user profile
+ `POST /api/users` - sign up
+ `PATCH /api/users/:userId` - edit user settings

### `friends`
+ `GET /api/friends` - returns list of current user's friends
+ `POST /api/friends` - send/accept friend request
+ `DELETE /api/friends/:userId` - remove friend/reject friend request

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - returns list of servers the user is in
+ `GET /api/servers/:serverId` - returns server information including a list of channels in the server
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:serverId` - edit a server
+ `DELETE /api/servers/:serverId` - delete a server

### `channels`
+ `GET /api/channels/:channelId` - returns channel information
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:channelId` - edit a channel
+ `DELETE /api/channels/:channelId` - delete a channel

### `messages`
+ `POST /api/messages` - creates a message
+ `PATCH /api/messages/:messageId` - edit a message
+ `DELETE /api/messages/:messageId` - delete a message