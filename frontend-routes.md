# Routes and Components
## `/login`
+ createSessionForm
## `/register`
+ createUserForm
## `/app`
+ splash screen
## `/channels/@me/:conversationId`
+ ChatHeader
+ ChatBox (ConversationIndexItem)
+ ConversationIndex
## `/servers/:serverId/:channelId` (Note: Servers should have a built in first channel called general on create)
+ MemberIndex and MemberIndexItem
+ ChannelIndex and ChannelIndexItem
+ ChatBox(channel messages )
+ ChannelHeader

### Only `/login` and `/signup` available for logged out users 
### All other routes require an logged in user 
