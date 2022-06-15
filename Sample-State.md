```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "DemoUser"
            },
        
        },
        servers: {
            1: {
                id: 1,
                serverName: "DemoUser Server",
                creatorId: 1
            }, 
           
        },
        channels: {
            1: {
                id: 1,
                channelName: "Rules",
                serverId: 1
            },
            2: {
                id: 2,
                channelName: "Random Topics",
                serverId: 1
            }
        },
        friendships: {
            1: {
                id: 1,
                userId: 1,
                friendId: 2
            }
        },
        messages: {
            1: {
                id: 1,
                senderId: 1,
                parentId: NULL,
                channelId: 1,
                body: "Hello World!"
            }
        },
   	 directMessages: {
     		 1: {
       	 id: 1,
        	 senderId: 1,
       	 dmParentId: NULL,
       	 body: "Hello other user"
      	},

    
       },
        serverMembers: {
            1: {
                id: 1,
                userId: 1,
                serverId: 1
            },
            2: {
                id: 2,
                userId: 2,
                serverId: 1
            }
        }
    },

        ui: {
            loading: false,
            modal: false
        },
  	session: {
    		currentUserId: 1
  	},

  	errors: {
    		login: ["Invalid or incorrect credentials"]
  	},
 
}
```