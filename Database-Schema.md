## DB Schema current as of 11/18/2023

### refer to each perspective page for greater detail on each record table

### `users`

| **Column Name** | **Data Type** | **Details**             |
|-----------------|---------------|-------------------------|
| `id`              | bigint      | not null, primary key   |
| `username`        | string      | index, not null         |
| `birthday`        | date        | not null                |
| `color_tag`       | integer     | not null                |
| `email`           | string      | unique, index, not null |
| `online`          | boolean     | default(FALSE), not null|
| `strife_id_tag`   | string      | unique, index, not null | 
| `profile_pic_url` | string      | can be null/blank       |
| `phone_number`    | string      | can be null/blank       |
| `password_digest` | string      | not null                |
| `session_token`   | string      | unique, index, not null |
| `created_at`      | datetime    | not null                |
| `updated_at`      | datetime    | not null                |

* `Indexes`

  * `email` (UNIQUE)
  * `username`
  *`session_token` (UNIQUE)
  * Index on `username` and `strife_id_tag` (username,strife_id_tag) (UNIQUE).

* Validations

  * ```username``` length is between 2 and 32 characters.
  * ```username```, ```uniqueness: {scope: :strife_id_tag}```
  * ```email``` is unique with a max length of 320 characters, currently validated ```{with: /\A[\w+-.]+@[a-z\d-]+(.[a-z\d-]+)*.[a-z]+\z/i,}```
  * ```phone_number``` can be null but is validated with a regex ```{with:/\+\d{1}\d{3}\d{3}\d{4}/}``` with a length of 12 chars.
  * `password` has a minimum length of 8 chars and a mx  length of 72 characters.
  * `strife_id_tag` is a 4 character length string with digits ranging from 0000 - 9999. Initialized after user is created
  * `color_tag` is a number between 1 - 10 auto generated only the bot account can have the value of 10. Initialized after user is created
  * `online` ```inclusion: {in: [true,false]}```

* Relationships to other records

  * ```has_many```:

    * ```owned_servers```
    * ```server_memberships```
    * ```dm_memberships``` 
    * ```owned_dm_servers```
    * ```dm_servers```    
    * ```messages```      
    * ```dm_messages```    
    * ```dm_members```     
    * ```servers_joined``` 
    * ```channel_memberships``` 
    * ```server_co_members```  
    * ```channel_joined```  
    * ```owned_channels```  
    * ```friendships```     
      * ```friends, -> {where friendships: { friend_request_status: 3}}```
      * ```outgoing_friend_requests, -> {where friendships: { friend_request_status: 1}}```
      * ```incoming_friend_requests, -> {where friendships: { friend_request_status: 2}}```
      * ```blocked_users, -> {where friendships: { friend_request_status: -1}}```
      * ``` blocked_by, -> {where friendships: { friend_request_status: -2}}```

  * ```has_one_attached```:

    * ```photo```
    * ```user_Banner```

* After Record creation

  * ```after_initialize```

    * `ensure_session_token` ensure session token is a new `urlsafe_base64` string 
    * `ensure_strife_id_tag` ensure random number 0000- 9999 to string
    * `ensure_color_tag`  ensure a number 1 - 9 with the value 10 manually assigned only for bot account of id: 1
 
  * `after_create`

    * `create_Friendship_With_Bot` creates a friendship with the bot account of id:1 upon user creation
    * `create_membership_to_Strife_Main` creates a server membership to the Welcome to $TR!F3 server.

### `servers`

| **Column Name**  | **Data Type** | **Details**                  |
|------------------|---------------|------------------------------|
| `id`             | bigint       | primary key, not null        |
| `server_owner_id`| integer       | foreign key, index, not null |
| `server_name`    | string        | index, not null              |
| `server_icon`    | string        | can be null/blank            |
| `invite_code`    | string        | index                        |
| `public`         | boolean       | not null                     |
| `created_at`     | datetime      | not null                     |
| `updated_at`     | datetime      | not null                     |

* `Indexes`

  * `server_owner_id` and `server_name` indexed for faster look up (the server_owner_id redirects back to the user that owns it) (server_owner_id,server_name) (UNIQUE)
    * Discord allows a user to have multiple servers of the same name, $TR!F3 does not allow this.
  * `invite_code` (UNIQUE)
  * `server_name`
  * `server_owner_id`

* Validations

  * `server_owner_id` ```uniqueness : {scope: :server_name}``` server names are unique to the owner (no owner can have two servers of the same name).
  *  `public` ```inclusion: {in:[true,false]}``` determines whether a server is public or private
  * `server_name` has a length 2 - 32 characters long and is unique to the server owner.
   
* Relationships to other records
  
  * `belongs_to`

    * `serverOwner`

  * `has_many`

    * `channels`
    * `server_members`
    * `members`
   
    * invitations   //has basic implementation, not fully completed (will be in $TR!F3-v5)
  
  * `has_one_attached`

    * `server_Icon`
    * `server_banner`
    * `invite_splash`
  
* After Record creation
  
  * `after_create`

     * `create_Default_Channel` upon server creation one general channel is created regardless of the server creation template being used. the server owner is also given a channel membership to this channel.
     * `create_OwnerShip`  when creating a server the user that created is the server owner and is given a membership to it 
     * `generate_Server_Invitation_Code` scans all servers created through $TRIFE and generates a string using a prepended url: 'https://strife.gg/'+ `SecureRandom.hex()` which is a unique invite code for the server. the reason why server invites are not unique is that they can be set to change after a certain time has passed and can be changed by the owner (will be implemented in $TR!F3-v5)

### `server_membership` 

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | bigint       | primary key, not null        |
| `user_id`       | integer       | foreign key, index, not null |
| `server_id`     | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

* `Indexes`

  * `server_id` references `servers` points to the server this server membership belongs too.
  * `user_id` references `users` points to the user this server membership belongs too.
  * `server_id` and `user_id`  (server_id,user_id) (UNIQUE) 

* Validations

  * `user_id` ```uniqueness: {scope: :server_id}``` user can only have one membership per server
  
* Relationships to other records
  
  * `belongs_to`
    
    * `server`
    * `user`

* Before Record Deletion

  * `before_destroy`
     
    * `destroy_Channel_MemberShips` - when a server membership is in the process of being destroyed first destroy all channel memberships a user has for all channels within that server then destroy the membership to the server.


### `channels`

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `channel_name`   | string        | not null                     |
| `server_id`     | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `channel_name` every server has at least one server 
- `server_id`  refers to the `server` that this channel belongs to`

### `messages` 

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `sender_id`     | integer       | foreign key, index, not null |
| `parent_message_id`     | integer       | index, foreign key         |
| `body`          | text          | not null                     |
| `channel_id`    | integer       | foreign key, not null        |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `sender_id` references to the `user_id` that sent the message
- `channel_id` references `channel id` where the message is sent on the server
- `parent_message_id` references to the first message in a reply message tree 

### `Direct_messages` 

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | primary key, not null |
| `user_id`       | integer       | index, not null       |
| `body`          | text          | not null              |
| `direct_msg_id` | integer       | foreign key, not null |
| `parent_dmsg_id`| integer       | index, foreign key    |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

- `direct_msg_id` references each individual direct message being sent
- direct messages will operate the same way as regular messages do,  except they are sent user to user privately 

### `friendships` 

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `user_id`       | integer       | foreign key, index, not null |
| `friend_id`     | integer       | foreign key, index, not null |
| `status`        | integer       | not null                     |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `status`  is a bool that indicates incoming, outgoing, and friends
- `user_id` and `friend_id` references `user accounts`

