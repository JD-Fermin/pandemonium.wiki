# HTML
 + GET/StaticPagesControllerRoot#root

# API Endpoints

## `users`
  + GET `api/users` - return all users
  + GET `/api/users/:id` - return specific user
  + POST `api/users` - signup
  
## `session`
  + POST `api/session` - sign in
  + DELETE `api/session` - sign out
## `servers`
  + GET `api/servers` - get all servers
  + GET `api/servers/:id` - get a specific server
  + POST `api/servers` - creates a server
  + PATCH `api/servers/:id` - update specific server (owner only)
  + DELETE `api/servers/:id` - delete specific server (owner only)
## `channels`
  + GET `api/channels` - get all channels
  + GET `api/channels/:id` - get a specific channel
  + POST `api/channels` - creates a channel (owner only)
  + PATCH `api/channels/:id` - update specific channel (owner only)
  + DELETE `api/channels/:id` - delete specific channel (owner only)
## `messages`
  + GET `api/messages` - get all messages
  + GET `api/message/:id` - get specific message
  + POST `api/messages` - create message