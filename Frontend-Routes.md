## Frontend Routes

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/settings`
  + `UserSettings`
+ `/friends`
  + `FriendsIndex`
+ `/users/:userId`
  + `DirectMessageShow`
    + `MessageIndex`
      + `MessageIndexItem`
+ `/servers/:serverId`
  + `ServerShow`
+ `/servers/:serverId/edit`
  + `ServerSettings`
+ `/servers/:serverId/channels/:channelId`
  + `ChannelShow`
    + `MessageIndex`
      + `MessageIndexItem`
+ `/channels/:channelId/edit`
  + `ChannelSettings`