### `users`

| **Column Name** | **Data Type** | **Details**             |
|-----------------|---------------|-------------------------|
| `id`              | integer       | primary key, not null   |
| `username`        | string        | index, not null         |
| `tags`             | string        | not null, min: 4        |
| `email`           | string        | unique, index, not null |
| `password_digest` | string        | not null                |
| `session_token`   | string        | unique, index, not null |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |

- `email`, `username`, and `session_token` are unique 
- `password` has a minimum length of 8 chars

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