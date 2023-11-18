# DB Schema current as of 11/18/2023

## Tables

* Refer to each respective page for greater detail on each record table.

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
  * `session_token` (UNIQUE)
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

* Relationships to other tables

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
      * ```blocked_by, -> {where friendships: { friend_request_status: -2}}```

  * ```has_one_attached```:

    * ```photo```
    * ```user_Banner```

* After Record creation

  * ```after_initialize```

    * `ensure_session_token` ensure session token is a new `urlsafe_base64` string.
    * `ensure_strife_id_tag` ensure random number 0000- 9999 to string.
    * `ensure_color_tag`  ensure a number 1 - 9 with the value 10 manually assigned only for bot account of id: 1

  * `after_create`

    * `create_Friendship_With_Bot` creates a friendship with the bot account of id:1 upon user creation
    * `create_membership_to_Strife_Main` creates a server membership to the Welcome to $TR!F3 server.

### `servers`

| **Column Name**  | **Data Type** | **Details**                  |
|------------------|---------------|------------------------------|
| `id`             | bigint        | primary key, not null        |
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
  * `public` ```inclusion: {in:[true,false]}``` determines whether a server is public or private
  * `server_name` has a length 2 - 32 characters long and is unique to the server owner.

* Relationships to other tables
  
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
| `id`            | bigint        | primary key, not null        |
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
  
* Relationships to other tables
  
  * `belongs_to`

    * `server`
    * `user`

* Before Record Deletion

  * `before_destroy`

    * `destroy_Channel_MemberShips` - when a server membership is in the process of being destroyed first destroy all channel memberships a user has for all channels within that server then destroy the membership to the server.

### `channels`

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | bigint        | primary key, not null        |
| `channel_name`  | string        | not null                     |
| `channel_type`  | integer       | not null                     |
| `server_id`     | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

* Indexes

  * `channel_name` and `server_id` a server can only have a channel with a unique name (note channel names are not case sensitive)(UNIQUE)  
  * `server_id`  refers to the `server` that this channel belongs to`

* Validations
  
  * `channel_name` ```uniqueness: {scope: :server_id}```
  * `channel_name` length is from 1 - 100 characters in length, not case senstive.
  * `channel_type` ```inclusion: {in: [1,2]}``` represents the type of channel the channels is will be expaned in $TR!F3-v5

* Relationship to other tables
  
  * `belongs_to`

    * `server`
  
  * `has_many`

    * `messages`
    * `channel_members`
    * `members`

* After Record Creation

  * `after_create`

    * `create_Channel_Membership` - creates a membership to the channel to the user that created it.

### `channel_memberships`

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | bigint        | primary key, not null        |
| `receiver_id`   | integer       | foreign key, not null        |
| `channel_id`    | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

* Indexes

  * `channel_id` and `receiver_id` user can only have one membership per channel (channel_id,receiver_id)(UNIQUE)  

* Validations
  
  * `receiver_id` ```uniqueness: {scope: :channel_id}```

* Relationship to other tables
  
  * `belongs_to`

    * `channel`
    * `member`
  
### `messages`

| **Column Name**    | **Data Type** | **Details**                  |
|--------------------|---------------|------------------------------|
| `id`               | integer       | primary key, not null        |
| `body`             | text          | not null                     |
| `author_id`        | integer       | foreign key, index, not null |
| `channel_id`       | integer       | foreign key, index, not null |
| `parent_message_id`| integer       | index                        |
| `replier_id`       | integer       | index                        |
| `created_at`       | datetime      | not null                     |
| `updated_at`       | datetime      | not null                     |

* Indexes

  * `author_id` user id that created the message.
  * `channel_id` the channel this message was created in.
  * `parent_message_id` quickly look up the references to the first message in a reply message tree.

* Validations

  * `body` length of 1 - 2000 characters long.

* Relationship to other tables

  * `belongs_to`

    * `user`
    * `channel`

### `dm_servers`

| **Column Name**  | **Data Type** | **Details**                  |
|------------------|---------------|------------------------------|
| `id`             | bigint        | primary key, not null        |
| `owner_id`       | integer       | foreign key, index, not null |
| `dm_server_name` | string        | index, can be null/blank     |
| `created_at`     | datetime      | not null                     |
| `updated_at`     | datetime      | not null                     |

* `Indexes`

  * `owner_id` user that created the dm

* Validations
  * `dm_server_name` has a length 1 - 200 characters long and can be nil, once a dm becomes a group chat and its name has been set by a user it cannot be nil again. If a name is not set a temporary name is given to the dm server where if it is a one to one dm the user that is not the current user their user name will be the name of the dm, while if the dm is a group chat which is 3 or more members that dm name will be all member names concatenated with "," except the current users name.

* Relationships to other tables
  
  * `belongs_to`

    * `user`

  * `has_many`

    * `dm_messages`
    * `dm_members`
    * `members`
  
  * `has_one_attached`

    * `gcIcon` if a dm every gets 3 or more members the ability to change the avatar for the dm is allowed.
  
* After Record creation
  
  * `after_create`

    * `add_dm_members` when a dm server is created multiple users can be invited at once their ids are taken and used to create a `dm_membership` to that dm server.

### `dm_members`

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | bigint        | primary key, not null        |
| `dm_member_id`  | integer       | foreign key, index, not null |
| `dm_server_id`  | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

* `Indexes`

  * `dm_server_id` references `dm servers` points to the dm server this dm server membership belongs too.
  * `dm_member_id` references `users` points to the user this dm server membership belongs too.
  * `dm_server_id` and `dm_member_id`  (dm_server_id,dm_member_id) (UNIQUE)

* Validations

  * `dm_member_id` ```uniqueness: {scope: :dm_server_id}``` user can only have one membership per dm_server
  
* Relationships to other tables
  
  * `belongs_to`

    * `dm_server`
    * `member`

### `dm_messages`

| **Column Name**    | **Data Type** | **Details**           |
|--------------------|---------------|-----------------------|
| `id`               | bigint        | primary key, not null |
| `body`             | text          | not null              |
| `sender_id`        | integer       | foreign key, not null |
| `dm_server_id`     | integer       | foreign key, not null |
| `parent_message_id`| integer       | index                 |
| `created_at`       | datetime      | not null              |
| `updated_at`       | datetime      | not null              |

* Indexes
  
  * `dm_server_id` - dm server id this dm message belongs to.
  * `parent_message_id` - root dm message of a reply chain (unused until $TR!F3-v5 needs replier_id).
  * `sender_id` user who is the author of the dm message

* Validations

  * `body` length of 1 - 2000 characters long.

* Relationships to other tables
  
  * `belongs_to`

    * `dm_server`
    * `message_creator`

### `friendships` also known as relationships

| **Column Name**        | **Data Type** | **Details**                  |
|------------------------|---------------|------------------------------|
| `id`                   | bigint        | primary key, not null        |
| `user_id`              | integer       | foreign key, index, not null |
| `friend_id`            | integer       | foreign key, index, not null |
| `friend_request_status`| integer       | not null                     |
| `created_at`           | datetime      | not null                     |
| `updated_at`           | datetime      | not null                     |

* Indexes
  
  * `user_id` and `friend_id` (user_id,friend_id) UNIQUE the  pair is unique.
  * `user_id` and `friend_request_status` references relationship status of a user to current user.

* Validations

  * `friend_request_status`, `inclusion: {in: [-2,-1,0,1,2,3]}` represents the relationship status between users
  * `friend_id`, `uniqueness: {scope: :user_id}` each relationship between 2 users is unique cannot friend the same person again while a core relationship is established between the two users. i.e any status that is not 0 means a relationship is eastablished.

  * `prevent_self_friending` prevent the user from adding themselves.

* Relationships to other tables
  
  * `belongs_to`

    * `user`
    * `friend`
