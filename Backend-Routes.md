## HTML
* GET / - StaticPagesController#root  - main home page of the app

## API Endpoints

### users

* GET /api/users - return the user profile info
* POST /api/users - create a user/new user sign up

### session (Authentication Stuff)
* POST /api/session - log into an existing account
* DELETE /api/session - log out of currently signed in account

### servers
* GET /api/servers - returns a page that shows the servers that the user has joined 
*GET /api/servers/:id - returns a server via its server id
* POST /api/servers - creates a new server
* PATCH /api/servers/:id - edit an existing server
* DELETE /api/servers/:id - remove a server

### channels
* GET /api/channels- returns a servers channels 
* GET /api/channels/:id - returns a specific channel of a server based on the channel id
* POST /api/channels- creates a new channel for a server 
* PATCH /api/channels/:id - edit an existing channel that belongs to an existing server
* DELETE /api/channels/:id - remove an existing channel from an existing server (restrictions do apply cannot delete the general channel along with a few others)

### messages
* POST /api/messages - creates a new message
* PATCH /api/messages/:id - edits an existing  message (already sent message)
* DELETE /api/messages/:id - delete a sent message by indexing to its id

### direct_messages  - works the same a messages but are mostly private messages unseen by others 
* POST /api/direct_messages - creates  a new message to be directly send to a user
* PATCH /api/direct_messages/:id - edits an existing direct message
* DELETE /api/direct_messages/:id - delete a sent direct message 

### server_memberships
* POST /api/server_memberships - creates/updates when a user joins and / or leaves other server 
* DELETE /api/server_memberships/:id - leave a server / delete said server from a users joined server list

### Friendships ("Friendship is magic" - mylittlepony)
* GET /api/friendships - returns all of the users friends
* POST /api/friendships - add a new friend
* DELETE /api/friendships/:id - remove/ delete/ revoke a friendship