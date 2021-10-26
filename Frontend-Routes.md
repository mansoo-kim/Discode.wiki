### When not logged in:
- `/login`
  - `SessionForm` - modal
- `/register`
  - `RegisterForm` - modal
### When logged in:
- `ServersList` - usually shown on left edge when logged in (not shown on splash page), can navigate between servers
- `UserInfo` - usually shown on the bottom below the `ConversationsIndex`/`ChannelsIndex`
- `/@me`
  - `ConversationsIndex` - always shown on left, has button to show `Friends`
  - `Conversation` - shown if specific conversation is selected
  - `Friends` - shown by default
    - `FriendsIndex` - list of friends
    - `FriendsNav` - options for displaying different status friends
- `/servers/:serverId/:channelId`
  - `ServerNav` - modal to show different server-related tasks
  - `ChannelsIndex` - always shown on left, can navigate between different channels in this server
  - `MembersIndex` - always shown on right
  - `Channel` - main component that shows messages of the channel

### General
- `/` 
  - `Splash`