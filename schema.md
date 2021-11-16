# Postgres Database Schema

## `users`

| column name |  data type  |  details  |
|---|---|---|
|  `id`  | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`


## `servers`

| column name |  data type  |  details  |
|---|---|---|
|  `id`  | integer | not null, primary key |
| `name` | string | not null, indexed, unique |
|  `description` | string | optional |
| `owner_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `name, unique: true`
- `owner_id` is a foreign key referencing the user that created the server

## `memberships`
This is a joins table for keeping track of members in a server.
| column name | type     | details                        |
|-------------|----------|--------------------------------|
| `id` | integer | not null, primary key |
| `user_id`    | integer  | not null, indexed, foreign key |
| `server_id`   | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

- `user_id` is a foreign key referencing a user 
- `server_id` is a foreign key referencing a server
## `channels`

| column name |  data type  |  details  |
|---|---|---|
|  `id`  | integer | not null, primary key |
| `name` | string | not null, indexed |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `server_id` is a foreign key referencing the server that contains the channel

## `messages`

| column name |  data type  |  details  |
|---|---|---|
|  `id`  | integer | not null, primary key |
| `content` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
|`type`|direct or channel | not null, indexed, foreign key|
|`type_id`|integer|not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `author_id` is a foreign key referencing the user that made the message
- type determines if message is either a channel message or direct message
- type id is a foreign key referring to the channel/direct_message id
## `channel_messages`
This is a joins table for keeping track of channel messages.
| column name | type     | details                        |
|-------------|----------|--------------------------------|
| `id` | integer | not null, primary key |
| `message_id`    | integer  | not null, indexed, foreign key |
| `channel_id`   | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

- `message_id` is a foreign key referencing a message
- `channel_id` is a foreign key referencing a channel

## `direct_messages`
This is a joins table for keeping track of private direct messages.
| column name | type     | details                        |
|-------------|----------|--------------------------------|
| `id` | integer | not null, primary key |
| `message_id`    | integer  | not null, indexed, foreign key |
| `receiver_id`   | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |
- `message_id` is a foreign key referencing a message
- `receiver_id` is a foreign key referencing a user