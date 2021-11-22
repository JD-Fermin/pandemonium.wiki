# Routes and Components
## `/`
+ splash screen
## `/login`
+ createSessionForm
## `/register`
+ createUserForm
## `/home`
+ App (component that contains all other components)
## `/users/:userId/conversations`
+ ChatHeader
+ ChatBox (ConversationIndexItem)
+ ConversationIndex
## `/servers/:serverId/channels/:channelId` (Note: Servers should have a built in first channel called general on create)
+ MemberIndex and MemberIndexItem
+ ChannelIndex and ChannelIndexItem
+ ChatBox(channel messages )
+ ChannelHeader

### Only `/login` and `/signup` available for logged out users 
### All other routes require a logged in user 
