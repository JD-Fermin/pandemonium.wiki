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


## `servers`

| column name |  data type  |  details  |
|---|---|---|
|  `id`  | integer | not null, primary key |
| `server_name` | string | not null, indexed, unique |
| `owner_id` | integer | not null, indexed, foreign key |
| `member_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `channels`

| column name |  data type  |  details  |
|---|---|---|
|  `id`  | integer | not null, primary key |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `messages`

| column name |  data type  |  details  |
|---|---|---|
|  `id`  | integer | not null, primary key |
| `content` | text | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `receiver_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


