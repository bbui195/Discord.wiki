## Frontend Routes

+ `/`
  + `Splash`
  + `App`
    + `ServerIndex`
      + `ServerIndexItem`
    + `Home`
      + `DirectMessageIndex`
        + `DirectMessageItem`
      + `Friends`
        + `FriendsIndex`
          + `FriendsIndexItem`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/settings`
  + `UserSettings`
+ `/friends`
  + `FriendIndex`
    + `FriendIndexItem`
+ `/users/:userId`
  + `DirectMessageShow`
    + `MessageIndex`
      + `MessageIndexItem`
+ `/servers/:serverId`
  + `ServerShow`
    + `ChannelIndex`
      + `ChannelIndexItem`
+ `/servers/:serverId/edit`
  + `ServerSettings`
+ `/servers/:serverId/channels/:channelId`
  + `ChannelShow`
    + `MessageIndex`
      + `MessageIndexItem`
+ `/channels/:channelId/edit`
  + `ChannelSettings`

Note: `/` will show `Splash` if not logged and `App` if logged in