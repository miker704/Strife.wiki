# Frontend Routes
* `/`
  * `splash`

* `/login`
  * `SessionForm` (login page)

* `/signup`
  * `SessionForm` (signup page)

* `/home`
  * `ServerIndex` (homepage/ dashboard lists joined servers)

* `/users/:userId`
  * `User Profile/ Info` (user profile and info)

* `/servers/new`
  * `ServerForm` (create a new Server)

* `/servers/:serverId/edit`
  * `ServerForm` (edit an existing server that a user owns)

* `/servers/:serverId`
  * `ServerShow` (shows only a single server)
  
* `/channels/show/:channelId`
  * `ChannelShow` (shows channels)

* `/channels/new`
  * `ChannelForm` (form to create a new channel)

* `/channels/:channelId/edit`
  * `ChannelForm` (form to edit/update an existing channel)

* `/messages/new`
  * `MessageForm` (create and send a new message)

* `/messages/:messageId/edit`
  * `MessageForm` (edit an existing sent message)
