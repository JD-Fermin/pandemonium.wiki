# Routes and Components
## `/`
+ splash screen
## `/login`
+ createSessionForm
## `/register`
+ createUserForm
## `/app`
+ App (component that contains all other components)
## `/channels/@me/:conversationId`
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
