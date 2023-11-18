## DB Schema current as of 11/18/2023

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

* Index on `email`, `username`,`session_token`,`strife_id_tag` and are unique 
* Index on `username` and `strife_id_tag` together and is unique.

* ```username``` length is between 2 and 32 characters.
* ```username```, ```uniqueness: {scope: :strife_id_tag}```
* ```email``` is unique with a max length of 320 characters, currently validated ```{with: /\A[\w+-.]+@[a-z\d-]+(.[a-z\d-]+)*.[a-z]+\z/i,}```
* ```phone_number``` can be null but is validated with a regex ```{with:/\+\d{1}\d{3}\d{3}\d{4}/}``` with a length of 12 chars.
* `password` has a minimum length of 8 chars and a mx  length of 72 characters.
* `strife_id_tag` is a 4 character length string with digits ranging from 0000 - 9999. Initialized after user is created
* `color_tag` is a number between 1 - 10 auto generated only the bot account can have the value of 10. Initialized after user is created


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



### `servers`

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `owner_id`      | integer       | foreign key, index, not null |
| `server_name`   | string        | index, not null              |
| `public`        | boolean       | not null                     |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `owner_id` and `server_name` indexed for faster look up (the owner id redirects back to the user that owns it)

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

### `server_memberships` 

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `user_id`       | integer       | foreign key, index, not null |
| `server_id`     | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `user_id` references `users`
- `server_id` references `servers`