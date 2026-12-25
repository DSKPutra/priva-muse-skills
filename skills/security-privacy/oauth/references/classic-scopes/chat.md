# Classic OAuth Scopes — Chat

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## Chat
### chat:read

View Chat Message Info

**Associated APIs:**

- [List shared space members](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceMembers)
- [List shared spaces](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaces)
- [List custom emojis](/docs/api/rest/reference/chat/methods/#operation/listCustomEmojis)
- [Get file info](/docs/api/rest/reference/chat/methods/#operation/getFileInfo)
- [List pinned history messages of channel](/docs/api/rest/reference/chat/methods/#operation/listChannelPinnedMessages)
- [Get a shared space](/docs/api/rest/reference/chat/methods/#operation/getASharedSpace)
- [List shared space channels](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceChannels)

### chat:read:admin

View Chat Message Info

**Associated APIs:**

- [List custom emojis](/docs/api/rest/reference/chat/methods/#operation/listCustomEmojis)
- [List shared space channels](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceChannels)
- [Get a shared space](/docs/api/rest/reference/chat/methods/#operation/getASharedSpace)
- [List shared space members](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceMembers)
- [List pinned history messages of channel](/docs/api/rest/reference/chat/methods/#operation/listChannelPinnedMessages)
- [List shared spaces](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaces)

### chat:write

Manage Chat Message Info

**Associated APIs:**

- [Delete a shared space](/docs/api/rest/reference/chat/methods/#operation/deleteSpace)
- [Create a shared space](/docs/api/rest/reference/chat/methods/#operation/createSpace)
- [List shared space members](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceMembers)
- [Add a custom emoji](/docs/api/rest/reference/chat/methods/#operation/addACustomEmoji)
- [Demote shared space administrators to members](/docs/api/rest/reference/chat/methods/#operation/demoteSpaceAdmins)
- [List custom emojis](/docs/api/rest/reference/chat/methods/#operation/listCustomEmojis)
- [Promote shared space members to administrators](/docs/api/rest/reference/chat/methods/#operation/promoteSpaceMembers)
- [Remove members from a shared space](/docs/api/rest/reference/chat/methods/#operation/deleteSpaceMembers)
- [Delete a chat file](/docs/api/rest/reference/chat/methods/#operation/deleteChatFile)
- [Update shared space settings](/docs/api/rest/reference/chat/methods/#operation/updateSharedSpaceSettings)
- [Transfer shared space ownership](/docs/api/rest/reference/chat/methods/#operation/transferSpaceOwner)
- [Move shared space channels](/docs/api/rest/reference/chat/methods/#operation/updateSharedSpaceChannels)
- [List pinned history messages of channel](/docs/api/rest/reference/chat/methods/#operation/listChannelPinnedMessages)
- [Delete a custom emoji](/docs/api/rest/reference/chat/methods/#operation/DeleteCustomEmoji)
- [Get a shared space](/docs/api/rest/reference/chat/methods/#operation/getASharedSpace)
- [List shared space channels](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceChannels)
- [Perform operations on the message of channel](/docs/api/rest/reference/chat/methods/#operation/PerformMessageOfChannel)
- [Add members to a shared space](/docs/api/rest/reference/chat/methods/#operation/addSpaceMembers)
- [List shared spaces](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaces)

### chat:write:admin

Manage Chat Message Info

**Associated APIs:**

- [List custom emojis](/docs/api/rest/reference/chat/methods/#operation/listCustomEmojis)
- [Create a shared space](/docs/api/rest/reference/chat/methods/#operation/createSpace)
- [Demote shared space administrators to members](/docs/api/rest/reference/chat/methods/#operation/demoteSpaceAdmins)
- [Add a custom emoji](/docs/api/rest/reference/chat/methods/#operation/addACustomEmoji)
- [List shared spaces](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaces)
- [Promote shared space members to administrators](/docs/api/rest/reference/chat/methods/#operation/promoteSpaceMembers)
- [Update shared space settings](/docs/api/rest/reference/chat/methods/#operation/updateSharedSpaceSettings)
- [Remove members from a shared space](/docs/api/rest/reference/chat/methods/#operation/deleteSpaceMembers)
- [Delete a custom emoji](/docs/api/rest/reference/chat/methods/#operation/DeleteCustomEmoji)
- [Add members to a shared space](/docs/api/rest/reference/chat/methods/#operation/addSpaceMembers)
- [Get a shared space](/docs/api/rest/reference/chat/methods/#operation/getASharedSpace)
- [List shared space channels](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceChannels)
- [Delete a shared space](/docs/api/rest/reference/chat/methods/#operation/deleteSpace)
- [List shared space members](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceMembers)
- [Transfer shared space ownership](/docs/api/rest/reference/chat/methods/#operation/transferSpaceOwner)

### chat_channel:read

View current user's team chat channels

**Associated APIs:**

- [Get a channel](/docs/api/rest/reference/chat/methods/#operation/getUserLevelChannel)
- [List channel members](/docs/api/rest/reference/chat/methods/#operation/listChannelMembers)
- [List channel administrators](/docs/api/rest/reference/chat/methods/#operation/listChannelAdministrators)
- [List the members of a mention group](/docs/api/rest/reference/chat/methods/#operation/listTheMembersOfMentionGroup)
- [Search user's or account's channels](/docs/api/rest/reference/chat/methods/#operation/searchChannels)
- [List channel mention groups](/docs/api/rest/reference/chat/methods/#operation/getChannelMentionGroup)
- [List user's channels](/docs/api/rest/reference/chat/methods/#operation/getChannels)

### chat_channel:read:admin

View all users' team chat channels

**Associated APIs:**

- [List channel activity logs](/docs/api/rest/reference/chat/methods/#operation/listChannelActivityLogs)
- [List user's channels](/docs/api/rest/reference/chat/methods/#operation/getChannels)
- [List channel members (Groups)](/docs/api/rest/reference/chat/methods/#operation/listChannelMembersGroups)
- [Get a channel](/docs/api/rest/reference/chat/methods/#operation/getUserLevelChannel)
- [List channel mention groups](/docs/api/rest/reference/chat/methods/#operation/getChannelMentionGroup)
- [List channel members](/docs/api/rest/reference/chat/methods/#operation/listChannelMembers)
- [List channel administrators](/docs/api/rest/reference/chat/methods/#operation/listChannelAdministrators)
- [List account's public channels](/docs/api/rest/reference/chat/methods/#operation/getAccountChannels)
- [Search user's or account's channels](/docs/api/rest/reference/chat/methods/#operation/searchChannels)
- [Get retention policy of a channel](/docs/api/rest/reference/chat/methods/#operation/getChannelRetention)

### chat_channel:read:member

View team chat channels as a member

**Associated APIs:**

- [List the members of a mention group](/docs/api/rest/reference/chat/methods/#operation/listTheMembersOfMentionGroup)

### chat_channel:write

View and manage current user's team chat channels

**Associated APIs:**

- [List user's channels](/docs/api/rest/reference/chat/methods/#operation/getChannels)
- [Batch demote channel administrators](/docs/api/rest/reference/chat/methods/#operation/batchDemoteChannelAdministrators)
- [Leave a channel](/docs/api/rest/reference/chat/methods/#operation/leaveChannel)
- [Perform operations on channels](/docs/api/rest/reference/chat/methods/#operation/PerformOperationsOnChannels)
- [Join a channel](/docs/api/rest/reference/chat/methods/#operation/joinChannel)
- [Search user's or account's channels](/docs/api/rest/reference/chat/methods/#operation/searchChannels)
- [Add channel members to a mention group](/docs/api/rest/reference/chat/methods/#operation/addAChannelMembersToMentionGroup)
- [Update a channel](/docs/api/rest/reference/chat/methods/#operation/updateUserLevelChannel)
- [Delete a channel mention group](/docs/api/rest/reference/chat/methods/#operation/deleteAChannelMentionGroup)
- [List channel members](/docs/api/rest/reference/chat/methods/#operation/listChannelMembers)
- [Invite channel members](/docs/api/rest/reference/chat/methods/#operation/InviteUserLevelChannelMembers)
- [Batch delete channels](/docs/api/rest/reference/chat/methods/#operation/batchDeleteChannelsAccountLevel)
- [Update a channel mention group information](/docs/api/rest/reference/chat/methods/#operation/updateChannelMentionGroup)
- [Create a channel mention group](/docs/api/rest/reference/chat/methods/#operation/createChannelMentionGroup)
- [Promote channel members to administrators](/docs/api/rest/reference/chat/methods/#operation/promoteChannelMembersAsAdmin)
- [Batch remove members from a user's channel](/docs/api/rest/reference/chat/methods/#operation/batchRemoveUserChannelMembers)
- [Get a channel](/docs/api/rest/reference/chat/methods/#operation/getUserLevelChannel)
- [Delete a channel](/docs/api/rest/reference/chat/methods/#operation/deleteChannel)
- [Batch remove members from a channel](/docs/api/rest/reference/chat/methods/#operation/batchRemoveChannelMembers)
- [Remove a member](/docs/api/rest/reference/chat/methods/#operation/removeAUserLevelChannelMember)
- [Create a channel](/docs/api/rest/reference/chat/methods/#operation/createChannel)
- [Remove channel mention group members](/docs/api/rest/reference/chat/methods/#operation/removeChannelMentionGroupMembers)

### chat_channel:write:admin

View and manage all users' team chat channels

**Associated APIs:**

- [Get a channel](/docs/api/rest/reference/chat/methods/#operation/getChannel)
- [Update a channel](/docs/api/rest/reference/chat/methods/#operation/updateChannel)
- [Batch remove members from a channel](/docs/api/rest/reference/chat/methods/#operation/batchRemoveChannelMembers)
- [Delete a channel](/docs/api/rest/reference/chat/methods/#operation/deleteChannel)
- [List channel members](/docs/api/rest/reference/chat/methods/#operation/listUserLevelChannelMembers)
- [Get retention policy of a channel](/docs/api/rest/reference/chat/methods/#operation/getChannelRetention)
- [Remove a member](/docs/api/rest/reference/chat/methods/#operation/removeAChannelMember)
- [List the members of a mention group](/docs/api/rest/reference/chat/methods/#operation/listTheMembersOfMentionGroup)
- [Update retention policy of a channel](/docs/api/rest/reference/chat/methods/#operation/updateChannelRetention)
- [Create a channel](/docs/api/rest/reference/chat/methods/#operation/createChannel)
- [Join a channel](/docs/api/rest/reference/chat/methods/#operation/joinChannel)
- [Remove channel mention group members](/docs/api/rest/reference/chat/methods/#operation/removeChannelMentionGroupMembers)
- [Search user's or account's channels](/docs/api/rest/reference/chat/methods/#operation/searchChannels)
- [Invite channel members (Groups)](/docs/api/rest/reference/chat/methods/#operation/inviteChannelMembersGroups)
- [Invite channel members](/docs/api/rest/reference/chat/methods/#operation/InviteUserLevelChannelMembers)
- [Batch demote channel administrators](/docs/api/rest/reference/chat/methods/#operation/batchDemoteChannelAdministrators)
- [List channel members (Groups)](/docs/api/rest/reference/chat/methods/#operation/listChannelMembersGroups)
- [Leave a channel](/docs/api/rest/reference/chat/methods/#operation/leaveChannel)
- [Remove a member (group)](/docs/api/rest/reference/chat/methods/#operation/removeAMemberGroup)
- [Perform operations on channels](/docs/api/rest/reference/chat/methods/#operation/PerformOperationsOnChannels)
- [Add channel members to a mention group](/docs/api/rest/reference/chat/methods/#operation/addAChannelMembersToMentionGroup)
- [List user's channels](/docs/api/rest/reference/chat/methods/#operation/getChannels)
- [Delete a channel mention group](/docs/api/rest/reference/chat/methods/#operation/deleteAChannelMentionGroup)
- [List account's public channels](/docs/api/rest/reference/chat/methods/#operation/getAccountChannels)
- [Batch delete channels](/docs/api/rest/reference/chat/methods/#operation/batchDeleteChannelsAccountLevel)
- [Update a channel mention group information](/docs/api/rest/reference/chat/methods/#operation/updateChannelMentionGroup)
- [Promote channel members to administrators](/docs/api/rest/reference/chat/methods/#operation/promoteChannelMembersAsAdmin)
- [Create a channel mention group](/docs/api/rest/reference/chat/methods/#operation/createChannelMentionGroup)
- [Batch remove members from a user's channel](/docs/api/rest/reference/chat/methods/#operation/batchRemoveUserChannelMembers)

### chat_contact:read

View current user's team chat contact information

**Associated APIs:**

- [Get user's contact details](/docs/api/rest/reference/chat/methods/#operation/getUserContact)
- [List user's contacts](/docs/api/rest/reference/chat/methods/#operation/getUserContacts)

### chat_contact:write

Send Contact Invitation

**Associated APIs:**

- [Send new contact invitation](/docs/api/rest/reference/chat/methods/#operation/sendNewContactInvitation)

### chat_contact:write:admin

Send contact invitation

**Associated APIs:**

- [Send new contact invitation](/docs/api/rest/reference/chat/methods/#operation/sendNewContactInvitation)

### chat_event:write

Manage your chat event info

**Associated APIs:**

- [Star or unstar a channel or contact user](/docs/api/rest/reference/chat/methods/#operation/starUnstarChannelContact)

### chat_event:write:admin

Manage account's chat event info

**Associated APIs:**

- [Star or unstar a channel or contact user](/docs/api/rest/reference/chat/methods/#operation/starUnstarChannelContact)

### chat_history_legal_hold:read:admin

View Chat History Legal Hold Info

**Associated APIs:**

- [List legal hold files by given matter](/docs/api/rest/reference/chat/methods/#operation/listLegalHoldFiles)
- [Download legal hold files for given matter](/docs/api/rest/reference/chat/methods/#operation/downloadLegalHoldFiles)
- [List legal hold matters](/docs/api/rest/reference/chat/methods/#operation/listLegalHoldMatters)

### chat_history_legal_hold:write:admin

Manage Chat History Legal Hold Info

**Associated APIs:**

- [Update legal hold matter](/docs/api/rest/reference/chat/methods/#operation/updateLegalHoldMatter)
- [List legal hold files by given matter](/docs/api/rest/reference/chat/methods/#operation/listLegalHoldFiles)
- [Download legal hold files for given matter](/docs/api/rest/reference/chat/methods/#operation/downloadLegalHoldFiles)
- [List legal hold matters](/docs/api/rest/reference/chat/methods/#operation/listLegalHoldMatters)
- [Delete legal hold matters](/docs/api/rest/reference/chat/methods/#operation/deleteLegalHoldMatters)
- [Add a legal hold matter](/docs/api/rest/reference/chat/methods/#operation/addLegalHoldMatter)

### chat_message:read

View current user's team chat messages

**Associated APIs:**

- [Get a forwarded message](/docs/api/rest/reference/chat/methods/#operation/getForwardedMessage)
- [Retrieve a thread](/docs/api/rest/reference/chat/methods/#operation/retrieveThread)
- [Get a message](/docs/api/rest/reference/chat/methods/#operation/getChatMessage)
- [List reminders](/docs/api/rest/reference/chat/methods/#operation/listReminders)
- [List bookmarks](/docs/api/rest/reference/chat/methods/#operation/fetchBookmarks)
- [List a user's chat sessions](/docs/api/rest/reference/chat/methods/#operation/getChatSessions)
- [List scheduled messages](/docs/api/rest/reference/chat/methods/#operation/listScheduledMessages)
- [List user's chat messages](/docs/api/rest/reference/chat/methods/#operation/getChatMessages)

### chat_message:read:admin

View all users' team chat messages

**Associated APIs:**

- [Get a message](/docs/api/rest/reference/chat/methods/#operation/getChatMessage)
- [Retrieve a thread](/docs/api/rest/reference/chat/methods/#operation/retrieveThread)
- [List user's chat messages](/docs/api/rest/reference/chat/methods/#operation/getChatMessages)
- [Get a forwarded message](/docs/api/rest/reference/chat/methods/#operation/getForwardedMessage)
- [List a user's chat sessions](/docs/api/rest/reference/chat/methods/#operation/getChatSessions)

### chat_message:write

View and manage current user's team chat messages

**Associated APIs:**

- [Mark message read or unread](/docs/api/rest/reference/chat/methods/#operation/markMessage)
- [Create a reminder message](/docs/api/rest/reference/chat/methods/#operation/createReminderForMessage)
- [Send a chat file](/docs/api/rest/reference/chat/methods/#operation/sendChatFile)
- [Send a chat message](/docs/api/rest/reference/chat/methods/#operation/sendaChatMessage)
- [React to a chat message](/docs/api/rest/reference/chat/methods/#operation/reactMessage)
- [Get a message](/docs/api/rest/reference/chat/methods/#operation/getChatMessage)
- [List bookmarks](/docs/api/rest/reference/chat/methods/#operation/fetchBookmarks)
- [Add or remove a bookmark](/docs/api/rest/reference/chat/methods/#operation/addOrRemoveABookmark)
- [Update a message](/docs/api/rest/reference/chat/methods/#operation/editMessage)
- [Delete a reminder for a message](/docs/api/rest/reference/chat/methods/#operation/deleteReminderForMessage)
- [Delete a scheduled message](/docs/api/rest/reference/chat/methods/#operation/deleteScheduleMessage)
- [Delete a message](/docs/api/rest/reference/chat/methods/#operation/deleteChatMessage)
- [Upload a chat file](/docs/api/rest/reference/chat/methods/#operation/uploadAChatFile)
- [List scheduled messages](/docs/api/rest/reference/chat/methods/#operation/listScheduledMessages)
- [List user's chat messages](/docs/api/rest/reference/chat/methods/#operation/getChatMessages)
- [Get a forwarded message](/docs/api/rest/reference/chat/methods/#operation/getForwardedMessage)

### chat_message:write:admin

View and manage all users' team chat messages

**Associated APIs:**

- [Get a forwarded message](/docs/api/rest/reference/chat/methods/#operation/getForwardedMessage)
- [Mark message read or unread](/docs/api/rest/reference/chat/methods/#operation/markMessage)
- [React to a chat message](/docs/api/rest/reference/chat/methods/#operation/reactMessage)
- [Delete a message](/docs/api/rest/reference/chat/methods/#operation/deleteChatMessage)
- [Send a chat message](/docs/api/rest/reference/chat/methods/#operation/sendaChatMessage)
- [Update a message](/docs/api/rest/reference/chat/methods/#operation/editMessage)
- [Get a message](/docs/api/rest/reference/chat/methods/#operation/getChatMessage)
- [Send a chat file](/docs/api/rest/reference/chat/methods/#operation/sendChatFile)
- [List user's chat messages](/docs/api/rest/reference/chat/methods/#operation/getChatMessages)
- [Upload a chat file](/docs/api/rest/reference/chat/methods/#operation/uploadAChatFile)

### chat_migration:read:admin

View information about a chat history migration

**Associated APIs:**

- [Get migrated Zoom user IDs](/docs/api/rest/reference/chat/methods/#operation/getMigrationUsersMapping)
- [Get migrated Zoom channel IDs](/docs/api/rest/reference/chat/methods/#operation/getMigrationChannelsMapping)

### chat_migration:write:admin

Migrate chat history from another vendor

**Associated APIs:**

- [Migrate channel members](/docs/api/rest/reference/chat/methods/#operation/MigrateChannelMembers)
- [Migrate 1:1 conversation or channel operations](/docs/api/rest/reference/chat/methods/#operation/Migrate1:1ConversationOrChannelOperations)
- [Migrate a chat channel](/docs/api/rest/reference/chat/methods/#operation/MigrateAChatChannel)
- [Migrate chat message reactions](/docs/api/rest/reference/chat/methods/#operation/MigrateChatMessageReactions)
- [Migrate chat messages](/docs/api/rest/reference/chat/methods/#operation/MigrateChatMessages)

### imchat:bot

Enable Chatbot within Zoom Team Chat Client

**Associated APIs:**

- [Delete a Chatbot message](/docs/api/rest/reference/chatbot/methods/#operation/deleteAChatbotMessage)
- [Send Chatbot messages](/docs/api/rest/reference/chatbot/methods/#operation/sendChatbot)
- [Link Unfurls](/docs/api/rest/reference/chatbot/methods/#operation/unfurlingLink)
- [Edit a Chatbot message](/docs/api/rest/reference/chatbot/methods/#operation/editChatbotMessage)

### imchat:read:admin

View all users history and channels

**Associated APIs:**

- [Get chat message reports](/docs/api/rest/reference/chat/methods/#operation/reportChatMessages)
- [Get chat sessions reports](/docs/api/rest/reference/chat/methods/#operation/reportChatSessions)

### imchat:write

Send a team chat message to a Zoom Team Chat user or channel

**Associated APIs:**

- [Send IM messages](/docs/api/rest/reference/chat/methods/#operation/sendimmessages)
