# Granular OAuth Scopes — Team Chat and Whiteboard

Endpoint-to-scope rows captured from https://developers.zoom.us/docs/integrations/oauth-scopes-granular/ . Index, scope format, and captured-data caveats: `../granular-scopes.md`.

## Team Chat

### Chat Channel Mention Group

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Add channel members to a mention group](/docs/api/rest/reference/chat/methods/#operation/addAChannelMembersToMentionGroup) | `team_chat:update:mention_group`, `team_chat:update:mention_group:admin` |
| [List channel mention groups](/docs/api/rest/reference/chat/methods/#operation/getChannelMentionGroup) | `team_chat:read:mention_group`, `team_chat:read:mention_group:admin` |
| [Remove channel mention group members](/docs/api/rest/reference/chat/methods/#operation/removeChannelMentionGroupMembers) | `team_chat:update:mention_group`, `team_chat:update:mention_group:admin` |
| [Update a channel mention group information](/docs/api/rest/reference/chat/methods/#operation/updateChannelMentionGroup) | `team_chat:update:mention_group`, `team_chat:update:mention_group:admin` |
| [Create a channel mention group](/docs/api/rest/reference/chat/methods/#operation/createChannelMentionGroup) | `team_chat:write:mention_group:admin`, `team_chat:write:mention_group` |
| [Delete a channel mention group](/docs/api/rest/reference/chat/methods/#operation/deleteAChannelMentionGroup) | `team_chat:delete:mention_group`, `team_chat:delete:mention_group:admin` |
| [List the members of a mention group](/docs/api/rest/reference/chat/methods/#operation/listTheMembersOfMentionGroup) | `team_chat:read:mention_group`, `team_chat:read:mention_group:admin` |

### Chat Channels

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List channel members](/docs/api/rest/reference/chat/methods/#operation/listUserLevelChannelMembers) | `team_chat:read:list_members`, `team_chat:read:list_members:admin` |
| [Create a channel](/docs/api/rest/reference/chat/methods/#operation/createChannel) | `team_chat:write:user_channel`, `team_chat:write:user_channel:admin` |
| [List channel members (Groups)](/docs/api/rest/reference/chat/methods/#operation/listChannelMembersGroups) | `team_chat:read:list_groups:admin` |
| [Update a channel](/docs/api/rest/reference/chat/methods/#operation/updateUserLevelChannel) | `team_chat:update:channel`, `team_chat:update:channel:admin` |
| [Remove a member (group)](/docs/api/rest/reference/chat/methods/#operation/removeAMemberGroup) | `team_chat:delete:group:admin` |
| [Remove a member](/docs/api/rest/reference/chat/methods/#operation/removeAUserLevelChannelMember) | `team_chat:delete:member`, `team_chat:delete:member:admin` |
| [List channel activity logs](/docs/api/rest/reference/chat/methods/#operation/listAllChannelActivityLogs) | `team_chat:read:list_channel_activity_logs:admin` |
| [Leave a channel](/docs/api/rest/reference/chat/methods/#operation/leaveChannel) | `team_chat:delete:member`, `team_chat:delete:member:admin` |
| [Perform operations on channels](/docs/api/rest/reference/chat/methods/#operation/PerformOperationsOnChannels) | `team_chat:update:archive_channels`, `team_chat:update:archive_channels:admin` |
| [List user's channels](/docs/api/rest/reference/chat/methods/#operation/getChannels) | `team_chat:read:list_user_channels`, `team_chat:read:list_user_channels:admin` |
| [Invite channel members (Groups)](/docs/api/rest/reference/chat/methods/#operation/inviteChannelMembersGroups) | `team_chat:write:groups:admin` |
| [Join a channel](/docs/api/rest/reference/chat/methods/#operation/joinChannel) | `team_chat:write:member` |
| [Invite channel members](/docs/api/rest/reference/chat/methods/#operation/InviteUserLevelChannelMembers) | `team_chat:write:members`, `team_chat:write:members:admin` |
| [Get a channel](/docs/api/rest/reference/chat/methods/#operation/getUserLevelChannel) | `team_chat:read:channel`, `team_chat:read:channel:admin` |
| [Delete a channel](/docs/api/rest/reference/chat/methods/#operation/deleteUserLevelChannel) | `team_chat:delete:channel`, `team_chat:delete:channel:admin` |
| [Batch remove members from a channel](/docs/api/rest/reference/chat/methods/#operation/batchRemoveChannelMembers) | `team_chat:delete:batch_members`, `team_chat:delete:batch_members:admin` |

### Chat Channels (Account-level)

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List channel administrators](/docs/api/rest/reference/chat/methods/#operation/listChannelAdministrators) | `team_chat:read:list_administrators:admin` |
| [Get a channel](/docs/api/rest/reference/chat/methods/#operation/getChannel) | `team_chat:read:user_channel`, `team_chat:read:user_channel:admin` |
| [Invite channel members](/docs/api/rest/reference/chat/methods/#operation/inviteChannelMembers) | `team_chat:write:members`, `team_chat:write:members:admin` |
| [Batch demote channel administrators](/docs/api/rest/reference/chat/methods/#operation/batchDemoteChannelAdministrators) | `team_chat:delete:batch_administrators:admin` |
| [Search user's or account's channels](/docs/api/rest/reference/chat/methods/#operation/searchChannels) | `team_chat:write:search_channels`, `team_chat:write:search_channels:admin` |
| [Promote channel members to administrators](/docs/api/rest/reference/chat/methods/#operation/promoteChannelMembersAsAdmin) | `team_chat:write:administrator:admin` |
| [Remove a member](/docs/api/rest/reference/chat/methods/#operation/removeAChannelMember) | `team_chat:delete:member:admin` |
| [Batch delete channels](/docs/api/rest/reference/chat/methods/#operation/batchDeleteChannelsAccountLevel) | `team_chat:delete:channels`, `team_chat:delete:channels:admin` |
| [List channel members](/docs/api/rest/reference/chat/methods/#operation/listChannelMembers) | `team_chat:read:list_members`, `team_chat:read:list_members:admin` |
| [Delete a channel](/docs/api/rest/reference/chat/methods/#operation/deleteChannel) | `team_chat:delete:user_channel`, `team_chat:delete:user_channel:admin` |
| [Update retention policy of a channel](/docs/api/rest/reference/chat/methods/#operation/updateChannelRetention) | `team_chat:update:retention:admin` |
| [Get retention policy of a channel](/docs/api/rest/reference/chat/methods/#operation/getChannelRetention) | `team_chat:read:retention:admin` |
| [List channel activity logs](/docs/api/rest/reference/chat/methods/#operation/listChannelActivityLogs) | `team_chat:read:list_channel_activity_logs:admin` |
| [List account's public channels](/docs/api/rest/reference/chat/methods/#operation/getAccountChannels) | `team_chat:read:list_channels:admin` |
| [Update a channel](/docs/api/rest/reference/chat/methods/#operation/updateChannel) | `team_chat:update:user_channel`, `team_chat:update:user_channel:admin` |
| [Batch remove members from a user's channel](/docs/api/rest/reference/chat/methods/#operation/batchRemoveUserChannelMembers) | `team_chat:delete:member:admin` |

### Chat Emoji

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Add a custom emoji](/docs/api/rest/reference/chat/methods/#operation/addACustomEmoji) | `team_chat:write:custom_emoji`, `team_chat:write:custom_emoji:admin` |
| [Delete a custom emoji](/docs/api/rest/reference/chat/methods/#operation/DeleteCustomEmoji) | `team_chat:delete:custom_emoji`, `team_chat:delete:custom_emoji:admin` |
| [List custom emojis](/docs/api/rest/reference/chat/methods/#operation/listCustomEmojis) | `team_chat:read:list_custom_emojis`, `team_chat:read:list_custom_emojis:admin` |

### Chat Files

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Send a chat file](/docs/api/rest/reference/chat/methods/#operation/sendChatFile) | `team_chat:write:message_files`, `team_chat:write:message_files:admin` |
| [Get file info](/docs/api/rest/reference/chat/methods/#operation/getFileInfo) | `team_chat:read:file`, `team_chat:read:file:admin` |
| [Upload a chat file](/docs/api/rest/reference/chat/methods/#operation/uploadAChatFile) | `team_chat:write:files`, `team_chat:write:files:admin` |
| [Delete a chat file](/docs/api/rest/reference/chat/methods/#operation/deleteChatFile) | `team_chat:delete:file`, `team_chat:delete:file:admin` |

### Chat Messages

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get a message](/docs/api/rest/reference/chat/methods/#operation/getChatMessage) | `team_chat:read:user_message`, `team_chat:read:user_message:admin` |
| [Delete a scheduled message](/docs/api/rest/reference/chat/methods/#operation/deleteScheduleMessage) | `team_chat:delete:scheduled_message` |
| [List pinned history messages of channel](/docs/api/rest/reference/chat/methods/#operation/listChannelPinnedMessages) | `team_chat:read:list_pinned_messages` |
| [React to a chat message](/docs/api/rest/reference/chat/methods/#operation/reactMessage) | `team_chat:update:message_emoji`, `team_chat:update:message_emoji:admin` |
| [Delete a message](/docs/api/rest/reference/chat/methods/#operation/deleteChatMessage) | `team_chat:delete:user_message`, `team_chat:delete:user_message:admin` |
| [Perform operations on the message of channel](/docs/api/rest/reference/chat/methods/#operation/PerformMessageOfChannel) | `team_chat:update:pin_message` |
| [Update a message](/docs/api/rest/reference/chat/methods/#operation/editMessage) | `team_chat:update:user_message`, `team_chat:update:user_message:admin` |
| [List user's chat messages](/docs/api/rest/reference/chat/methods/#operation/getChatMessages) | `team_chat:read:list_user_messages`, `team_chat:read:list_user_messages:admin` |
| [Get a forwarded message](/docs/api/rest/reference/chat/methods/#operation/getForwardedMessage) | `team_chat:read:user_message`, `team_chat:read:user_message:admin` |
| [Add or remove a bookmark](/docs/api/rest/reference/chat/methods/#operation/addOrRemoveABookmark) | `team_chat:update:bookmark` |
| [List scheduled messages](/docs/api/rest/reference/chat/methods/#operation/listScheduledMessages) | `team_chat:read:list_scheduled_messages` |
| [Send a chat message](/docs/api/rest/reference/chat/methods/#operation/sendaChatMessage) | `team_chat:write:user_message`, `team_chat:write:user_message:admin` |
| [List bookmarks](/docs/api/rest/reference/chat/methods/#operation/fetchBookmarks) | `team_chat:read:list_bookmarks` |
| [Mark message read or unread](/docs/api/rest/reference/chat/methods/#operation/markMessage) | `team_chat:update:message_status`, `team_chat:update:message_status:admin` |
| [Retrieve a thread](/docs/api/rest/reference/chat/methods/#operation/retrieveThread) | `team_chat:read:thread_message`, `team_chat:read:thread_message:admin` |

### Chat Migration

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get migrated Zoom channel IDs](/docs/api/rest/reference/chat/methods/#operation/getMigrationChannelsMapping) | `team_chat:read:migrated_channels:admin` |
| [Migrate channel members](/docs/api/rest/reference/chat/methods/#operation/MigrateChannelMembers) | `team_chat:write:migrate_channel_members:admin` |
| [Get migrated Zoom user IDs](/docs/api/rest/reference/chat/methods/#operation/getMigrationUsersMapping) | `team_chat:read:migrated_users:admin` |
| [Migrate chat messages](/docs/api/rest/reference/chat/methods/#operation/MigrateChatMessages) | `team_chat:write:migrate_chat_messages:admin` |
| [Migrate a chat channel](/docs/api/rest/reference/chat/methods/#operation/MigrateAChatChannel) | `team_chat:write:migrate_a_chat_channel:admin` |
| [Migrate chat message reactions](/docs/api/rest/reference/chat/methods/#operation/MigrateChatMessageReactions) | `team_chat:write:migrate_chat_message_reactions:admin` |

### Chat Reminder

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List reminders](/docs/api/rest/reference/chat/methods/#operation/listReminders) | `team_chat:read:list_reminders` |
| [Create a reminder message](/docs/api/rest/reference/chat/methods/#operation/createReminderForMessage) | `team_chat:write:reminder` |
| [Delete a reminder for a message](/docs/api/rest/reference/chat/methods/#operation/deleteReminderForMessage) | `team_chat:delete:reminder` |

### Chat Sessions

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Star or unstar a channel or contact user](/docs/api/rest/reference/chat/methods/#operation/starUnstarChannelContact) | `team_chat:update:chat_control`, `team_chat:update:chat_control:admin` |
| [List a user's chat sessions](/docs/api/rest/reference/chat/methods/#operation/getChatSessions) | `team_chat:read:list_user_sessions`, `team_chat:read:list_user_sessions:admin` |

### Contacts

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get user's contact details](/docs/api/rest/reference/chat/methods/#operation/getUserContact) | `team_chat:read:contact` |
| [Search company contacts](/docs/api/rest/reference/chat/methods/#operation/searchCompanyContacts) | `contact:read:list_contacts`, `contact:read:list_contacts:admin` |
| [List user's contacts](/docs/api/rest/reference/chat/methods/#operation/getUserContacts) | `team_chat:read:list_contacts` |

### IM Groups

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroupUpdate) | `contact_group:update:group:admin` |
| [Update an IM directory group](/docs/api/rest/reference/chat/ma/#operation/imGroupUpdate) | `contact_group:update:group:master` |
| [Add IM directory group members](/docs/api/rest/reference/chat/methods/#operation/imGroupMembersCreate) | `contact_group:write:member:admin` |
| [Add IM directory group members](/docs/api/rest/reference/chat/ma/#operation/imGroupMembersCreate) | `contact_group:write:member:master` |
| [List IM directory groups](/docs/api/rest/reference/chat/methods/#operation/imGroups) | `contact_group:read:list_groups:admin` |
| [List IM directory groups](/docs/api/rest/reference/chat/ma/#operation/imGroups) | `contact_group:read:list_groups:master` |
| [Delete an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroupDelete) | `contact_group:delete:group:admin` |
| [Delete an IM directory group](/docs/api/rest/reference/chat/ma/#operation/imGroupDelete) | `contact_group:delete:group:master` |
| [Retrieve an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroup) | `contact_group:read:group:admin` |
| [Retrieve an IM directory group](/docs/api/rest/reference/chat/ma/#operation/imGroup) | `contact_group:read:group:master` |
| [Delete IM directory group member](/docs/api/rest/reference/chat/methods/#operation/imGroupMembersDelete) | `contact_group:delete:member:admin` |
| [Delete IM directory group member](/docs/api/rest/reference/chat/ma/#operation/imGroupMembersDelete) | `contact_group:delete:member:master` |
| [Create an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroupCreate) | `contact_group:write:group:admin` |
| [Create an IM directory group](/docs/api/rest/reference/chat/ma/#operation/imGroupCreate) | `contact_group:write:group:master` |
| [List IM directory group members](/docs/api/rest/reference/chat/methods/#operation/imGroupMembers) | `contact_group:read:list_members:admin` |
| [List IM directory group members](/docs/api/rest/reference/chat/ma/#operation/imGroupMembers) | `contact_group:read:list_members:master` |

### Invitations

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Send new contact invitation](/docs/api/rest/reference/chat/methods/#operation/sendNewContactInvitation) | `team_chat:write:contact_information:admin`, `team_chat:write:contact_information` |

### Legal Hold

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Add a legal hold matter](/docs/api/rest/reference/chat/methods/#operation/addLegalHoldMatter) | `team_chat:write:legal_hold_matter:admin` |
| [Download legal hold files for given matter](/docs/api/rest/reference/chat/methods/#operation/downloadLegalHoldFiles) | `team_chat:read:legal_hold_matter_file:admin` |
| [List legal hold files by given matter](/docs/api/rest/reference/chat/methods/#operation/listLegalHoldFiles) | `team_chat:read:list_legal_hold_matter_files:admin` |
| [Update legal hold matter](/docs/api/rest/reference/chat/methods/#operation/updateLegalHoldMatter) | `team_chat:update:legal_hold_matter:admin` |
| [List legal hold matters](/docs/api/rest/reference/chat/methods/#operation/listLegalHoldMatters) | `team_chat:read:list_legal_hold_matters:admin` |
| [Delete legal hold matters](/docs/api/rest/reference/chat/methods/#operation/deleteLegalHoldMatters) | `team_chat:delete:legal_hold_matter:admin` |

### Reports

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get chat sessions reports](/docs/api/rest/reference/chat/methods/#operation/reportChatSessions) | `report:read:list_chat_sessions:admin` |
| [Get chat message reports](/docs/api/rest/reference/chat/methods/#operation/reportChatMessages) | `report:read:chat_session:admin` |

### Shared Spaces

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Remove members from a shared space](/docs/api/rest/reference/chat/methods/#operation/deleteSpaceMembers) | `team_chat:delete:shared_space_members`, `team_chat:delete:shared_space_members:admin` |
| [List shared spaces](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaces) | `team_chat:read:list_shared_spaces`, `team_chat:read:list_shared_spaces:admin` |
| [List shared space members](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceMembers) | `team_chat:read:list_shared_space_members`, `team_chat:read:list_shared_space_members:admin` |
| [Delete a shared space](/docs/api/rest/reference/chat/methods/#operation/deleteSpace) | `team_chat:delete:shared_space`, `team_chat:delete:shared_space:admin` |
| [Get a shared space](/docs/api/rest/reference/chat/methods/#operation/getASharedSpace) | `team_chat:read:shared_space`, `team_chat:read:shared_space:admin` |
| [Update shared space settings](/docs/api/rest/reference/chat/methods/#operation/updateSharedSpaceSettings) | `team_chat:update:shared_space`, `team_chat:update:shared_space:admin` |
| [Promote shared space members to administrators](/docs/api/rest/reference/chat/methods/#operation/promoteSpaceMembers) | `team_chat:write:shared_space_administrators`, `team_chat:write:shared_space_administrators:admin` |
| [List shared space channels](/docs/api/rest/reference/chat/methods/#operation/listSharedSpaceChannels) | `team_chat:read:list_shared_space_channels`, `team_chat:read:list_shared_space_channels:admin` |
| [Add members to a shared space](/docs/api/rest/reference/chat/methods/#operation/addSpaceMembers) | `team_chat:write:shared_space_members`, `team_chat:write:shared_space_members:admin` |
| [Demote shared space administrators to members](/docs/api/rest/reference/chat/methods/#operation/demoteSpaceAdmins) | `team_chat:delete:shared_space_administrators`, `team_chat:delete:shared_space_administrators:admin` |
| [Create a shared space](/docs/api/rest/reference/chat/methods/#operation/createSpace) | `team_chat:write:shared_space`, `team_chat:write:shared_space:admin` |
| [Move shared space channels](/docs/api/rest/reference/chat/methods/#operation/updateSharedSpaceChannels) | `team_chat:update:shared_space_channels` |
| [Transfer shared space ownership](/docs/api/rest/reference/chat/methods/#operation/transferSpaceOwner) | `team_chat:update:shared_space_owner`, `team_chat:update:shared_space_owner:admin` |

## Whiteboard

### Archiving

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List whiteboards sessions](/docs/api/rest/reference/Whiteboard/methods/#operation/Createwhiteboardsarchivefiles) | `whiteboard:read:list_sessions`, `whiteboard:read:list_sessions:admin` |
| [Download Whiteboards activity file](/docs/api/rest/reference/Whiteboard/methods/#operation/Downloadwhiteboardsactivityfile) | `whiteboard:read:archived_file`, `whiteboard:read:archived_file:admin` |
| [List whiteboard sessions activities](/docs/api/rest/reference/Whiteboard/methods/#operation/Listwhiteboardsessionsarchivedfiles) | `whiteboard:read:session`, `whiteboard:read:session:admin` |

### Collaborator

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Share a whiteboard to new users or team chat channels.](/docs/api/rest/reference/Whiteboard/methods/#operation/AddAWhiteboardCollaborator) | `whiteboard:write:collaborator:admin` |
| [Update whiteboard collaborators](/docs/api/rest/reference/Whiteboard/methods/#operation/UpdateAWhiteboardCollaborator) | `whiteboard:update:collaborator:admin` |
| [Get collaborators of a whiteboard](/docs/api/rest/reference/Whiteboard/methods/#operation/GetAWhiteboardCollaborator) | `whiteboard:read:list_collaborators:admin` |
| [Remove the collaborator from a whiteboard](/docs/api/rest/reference/Whiteboard/methods/#operation/DeleteAWhiteboardCollaborator) | `whiteboard:delete:collaborator:admin` |

### Document

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get a whiteboard](/docs/api/rest/reference/Whiteboard/methods/#operation/GetAWhiteboard) | `whiteboard:read:whiteboard:admin`, `whiteboard:read:whiteboard` |
| [Update whiteboard basic information](/docs/api/rest/reference/Whiteboard/methods/#operation/UpdateAWhiteboardMetadata) | `whiteboard:update:whiteboard:admin` |
| [Create a new whiteboard](/docs/api/rest/reference/Whiteboard/methods/#operation/newWhiteboardCreate) | `whiteboard:write:whiteboard` |
| [Delete a whiteboard](/docs/api/rest/reference/Whiteboard/methods/#operation/DeleteAWhiteboard) | `whiteboard:delete:whiteboard:admin`, `whiteboard:delete:whiteboard` |
| [List all whiteboards](/docs/api/rest/reference/Whiteboard/methods/#operation/ListWhiteboards) | `whiteboard:read:list_whiteboards:admin`, `whiteboard:read:list_whiteboards` |

### Export

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Download whiteboard export](/docs/api/rest/reference/Whiteboard/methods/#operation/Downloadwhiteboardexport) | `whiteboard:read:export`, `whiteboard:read:export:admin` |
| [Get whiteboard export generation status](/docs/api/rest/reference/Whiteboard/methods/#operation/Getwhiteboardexportdatagenerationstatus) | `whiteboard:read:export`, `whiteboard:read:export:admin` |
| [Create whiteboard export](/docs/api/rest/reference/Whiteboard/methods/#operation/Createwhiteboardsexport) | `whiteboard:write:export`, `whiteboard:write:export:admin` |

### File

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Download Imported Whiteboard File](/docs/api/rest/reference/Whiteboard/methods/#operation/Downloadembeddedwhiteboardfile) | `whiteboard:read:file`, `whiteboard:read:file:admin` |
| [Upload file for whiteboard import](/docs/api/rest/reference/Whiteboard/methods/#operation/Uploadfileforwhiteboardimport) | `whiteboard:write:file`, `whiteboard:write:file:admin` |

### Import

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get whiteboard import status](/docs/api/rest/reference/Whiteboard/methods/#operation/GetWhiteboardimportstatus) | `whiteboard:read:import:admin`, `whiteboard:read:import` |
| [Create a new whiteboard by import](/docs/api/rest/reference/Whiteboard/methods/#operation/CreateWhiteboardImport) | `whiteboard:write:import`, `whiteboard:write:import:admin` |

### Project

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Share a project to new users](/docs/api/rest/reference/Whiteboard/methods/#operation/Shareaprojecttonewusers) | `whiteboard:write:project_collaborator`, `whiteboard:write:project_collaborator:admin` |
| [Move whiteboards to a project](/docs/api/rest/reference/Whiteboard/methods/#operation/Movewhiteboardstoproject) | `whiteboard:write:project_whiteboard`, `whiteboard:write:project_whiteboard:admin` |
| [Create a new project](/docs/api/rest/reference/Whiteboard/methods/#operation/Createproject) | `whiteboard:write:project`, `whiteboard:write:project:admin` |
| [Remove whiteboards from a project](/docs/api/rest/reference/Whiteboard/methods/#operation/Removewhiteboardsfromaproject) | `whiteboard:delete:project_whiteboard`, `whiteboard:delete:project_whiteboard:admin` |
| [Remove the collaborator from a project](/docs/api/rest/reference/Whiteboard/methods/#operation/Removethecollaboratorfromaproject) | `whiteboard:delete:project_collaborator:admin`, `whiteboard:delete:project_collaborator` |
| [Delete a project](/docs/api/rest/reference/Whiteboard/methods/#operation/Deleteproject) | `whiteboard:delete:project`, `whiteboard:delete:project:admin` |
| [Update project basic information](/docs/api/rest/reference/Whiteboard/methods/#operation/Updateproject) | `whiteboard:update:project:admin`, `whiteboard:update:project` |
| [List all projects](/docs/api/rest/reference/Whiteboard/methods/#operation/Listallprojects) | `whiteboard:read:list_projects:admin`, `whiteboard:read:list_projects` |
| [Get collaborators of a project](/docs/api/rest/reference/Whiteboard/methods/#operation/Getcollaboratorsofaproject) | `whiteboard:read:project_collaborator`, `whiteboard:read:project_collaborator:admin` |
| [Update project collaborators](/docs/api/rest/reference/Whiteboard/methods/#operation/Updateprojectcollaborators) | `whiteboard:update:project_collaborator`, `whiteboard:update:project_collaborator:admin` |
| [Get a project](/docs/api/rest/reference/Whiteboard/methods/#operation/Getaproject) | `whiteboard:read:project`, `whiteboard:read:project:admin` |

### Settings

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update whiteboard share setting](/docs/api/rest/reference/Whiteboard/methods/#operation/UpdateAWhiteboardShareSetting) | `whiteboard:update:share_setting:admin`, `whiteboard:update:share_setting` |
