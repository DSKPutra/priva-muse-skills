# Granular OAuth Scopes — Zoom User and Zoom Video Management

Endpoint-to-scope rows captured from https://developers.zoom.us/docs/integrations/oauth-scopes-granular/ . Index, scope format, and captured-data caveats: `../granular-scopes.md`.

## Zoom User

### Divisions

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Create a division](/docs/api/rest/reference/user/methods/#operation/Createadivision) | `division:write:division:admin` |
| [Get a division](/docs/api/rest/reference/user/methods/#operation/Getdivision) | `division:read:division:admin` |
| [List divisions](/docs/api/rest/reference/user/methods/#operation/listDivisions) | `division:read:list_divisions:admin` |
| [List division members](/docs/api/rest/reference/user/methods/#operation/listDivisionMembers) | `division:read:member:admin` |
| [Delete a division](/docs/api/rest/reference/user/methods/#operation/Deletedivision) | `division:delete:division:admin` |
| [Assign a division](/docs/api/rest/reference/user/methods/#operation/assigndivisionMember) | `division:write:member:admin` |
| [Update a division](/docs/api/rest/reference/user/methods/#operation/Updateadivision) | `division:update:division:admin` |

### Groups

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Delete Virtual Background files](/docs/api/rest/reference/user/methods/#operation/delGroupVB) | `group:delete:virtual_background_files:admin` |
| [Delete Virtual Background files](/docs/api/rest/reference/user/ma/#operation/delGroupVB) | `group:delete:virtual_background_files:master` |
| [Upload Virtual Background files](/docs/api/rest/reference/user/methods/#operation/uploadGroupVB) | `group:write:virtual_background_files:admin` |
| [Upload Virtual Background files](/docs/api/rest/reference/user/ma/#operation/uploadGroupVB) | `group:write:virtual_background_files:master` |
| [List group channels](/docs/api/rest/reference/user/methods/#operation/groupChannels) | `group:read:list_channels:admin` |
| [List group channels](/docs/api/rest/reference/user/ma/#operation/groupChannels) | `group:read:list_channels:master` |
| [Add group members](/docs/api/rest/reference/user/methods/#operation/groupMembersCreate) | `group:write:member:admin` |
| [Add group members](/docs/api/rest/reference/user/ma/#operation/groupMembersCreate) | `group:write:member:master` |
| [Delete a group admin](/docs/api/rest/reference/user/methods/#operation/groupAdminsDelete) | `group:delete:administrator:admin` |
| [Delete a group admin](/docs/api/rest/reference/user/ma/#operation/groupAdminsDelete) | `group:delete:administrator:master` |
| [Update a group](/docs/api/rest/reference/user/methods/#operation/groupUpdate) | `group:update:group:admin` |
| [Update a group](/docs/api/rest/reference/user/ma/#operation/groupUpdate) | `group:update:group:master` |
| [Update locked settings](/docs/api/rest/reference/user/methods/#operation/groupLockedSettings) | `group:update:lock_settings:admin` |
| [Update locked settings](/docs/api/rest/reference/user/ma/#operation/groupLockedSettings) | `group:update:lock_settings:master` |
| [Create a group](/docs/api/rest/reference/user/methods/#operation/groupCreate) | `group:write:group:admin` |
| [Create a group](/docs/api/rest/reference/user/ma/#operation/groupCreate) | `group:write:group:master` |
| [Get locked settings](/docs/api/rest/reference/user/methods/#operation/getGroupLockSettings) | `group:read:lock_settings:admin` |
| [Get locked settings](/docs/api/rest/reference/user/ma/#operation/getGroupLockSettings) | `group:read:lock_settings:master` |
| [Update a group's settings](/docs/api/rest/reference/user/methods/#operation/updateGroupSettings) | `group:update:settings:admin` |
| [Update a group's settings](/docs/api/rest/reference/user/ma/#operation/updateGroupSettings) | `group:update:settings:master` |
| [Update a group's webinar registration settings](/docs/api/rest/reference/user/methods/#operation/groupSettingsRegistrationUpdate) | `group:update:registration_settings:admin` |
| [Update a group's webinar registration settings](/docs/api/rest/reference/user/ma/#operation/groupSettingsRegistrationUpdate) | `group:update:registration_settings:master` |
| [List group admins](/docs/api/rest/reference/user/methods/#operation/groupAdmins) | `group:read:administrator:admin` |
| [List group admins](/docs/api/rest/reference/user/ma/#operation/groupAdmins) | `group:read:administrator:master` |
| [Delete a group member](/docs/api/rest/reference/user/methods/#operation/groupMembersDelete) | `group:delete:member:admin` |
| [Delete a group member](/docs/api/rest/reference/user/ma/#operation/groupMembersDelete) | `group:delete:member:master` |
| [List groups](/docs/api/rest/reference/user/methods/#operation/groups) | `group:read:list_groups:admin` |
| [List groups](/docs/api/rest/reference/user/ma/#operation/groups) | `group:read:list_groups:master` |
| [Get a group](/docs/api/rest/reference/user/methods/#operation/group) | `group:read:group:admin` |
| [Get a group](/docs/api/rest/reference/user/ma/#operation/group) | `group:read:group:master` |
| [Get a group's settings](/docs/api/rest/reference/user/methods/#operation/getGroupSettings) | `group:read:settings:admin` |
| [Get a group's settings](/docs/api/rest/reference/user/ma/#operation/getGroupSettings) | `group:read:settings:master` |
| [Add group admins](/docs/api/rest/reference/user/methods/#operation/groupAdminsCreate) | `group:write:administrator:admin` |
| [List group members](/docs/api/rest/reference/user/methods/#operation/groupMembers) | `group:read:list_members:admin` |
| [List group members](/docs/api/rest/reference/user/ma/#operation/groupMembers) | `group:read:list_members:master` |
| [Update a group member](/docs/api/rest/reference/user/methods/#operation/updateAGroupMember) | `group:update:member:admin` |
| [Update a group member](/docs/api/rest/reference/user/ma/#operation/updateAGroupMember) | `group:update:member:master` |
| [Delete a group](/docs/api/rest/reference/user/methods/#operation/groupDelete) | `group:delete:group:admin` |
| [Delete a group](/docs/api/rest/reference/user/ma/#operation/groupDelete) | `group:delete:group:master` |
| [Get a group's webinar registration settings](/docs/api/rest/reference/user/methods/#operation/groupSettingsRegistration) | `group:read:registration_settings:admin` |
| [Get a group's webinar registration settings](/docs/api/rest/reference/user/ma/#operation/groupSettingsRegistration) | `group:read:registration_settings:master` |

### Users

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List a user's collaboration devices](/docs/api/rest/reference/user/methods/#operation/listCollaborationDevices) | `user:read:list_collaboration_devices`, `user:read:list_collaboration_devices:admin` |
| [Get meeting summary templates](/docs/api/rest/reference/user/methods/#operation/Getmeetingsummarytemplates) | `user:read:settings`, `user:read:settings:admin` |
| [Get user permissions](/docs/api/rest/reference/user/methods/#operation/userPermission) | `user:read:list_permissions`, `user:read:list_permissions:admin` |
| [Get user permissions](/docs/api/rest/reference/user/ma/#operation/userPermission) | `user:read:list_permissions:master` |
| [Delete a scheduler](/docs/api/rest/reference/user/methods/#operation/userSchedulerDelete) | `user:delete:scheduler`, `user:delete:scheduler:admin` |
| [Delete a scheduler](/docs/api/rest/reference/user/ma/#operation/userSchedulerDelete) | `user:delete:scheduler:master` |
| [Get user settings](/docs/api/rest/reference/user/methods/#operation/userSettings) | `user:read:settings`, `user:read:settings:admin` |
| [Get user settings](/docs/api/rest/reference/user/ma/#operation/userSettings) | `user:read:settings:master` |
| [Add assistants](/docs/api/rest/reference/user/methods/#operation/userAssistantCreate) | `user:write:assistant`, `user:write:assistant:admin` |
| [Add assistants](/docs/api/rest/reference/user/ma/#operation/userAssistantCreate) | `user:write:assistant:master` |
| [Update a user's presence status](/docs/api/rest/reference/user/methods/#operation/updatePresenceStatus) | `user:update:presence_status`, `user:update:presence_status:admin` |
| [Get a user](/docs/api/rest/reference/user/methods/#operation/user) | `user:read:user`, `user:read:user:admin` |
| [Get a user](/docs/api/rest/reference/user/ma/#operation/user) | `user:read:user:master` |
| [Upload a user's profile picture](/docs/api/rest/reference/user/methods/#operation/userPicture) | `user:write:profile_picture`, `user:write:profile_picture:admin` |
| [Upload a user's profile picture](/docs/api/rest/reference/user/ma/#operation/userPicture) | `user:write:profile_picture:master` |
| [Update user status](/docs/api/rest/reference/user/methods/#operation/userStatus) | `user:update:status`, `user:update:status:admin` |
| [Update user status](/docs/api/rest/reference/user/ma/#operation/userStatus) | `user:update:status:master` |
| [Get user summary](/docs/api/rest/reference/user/methods/#operation/userSummary) | `user:read:summary:admin` |
| [Get user summary](/docs/api/rest/reference/user/ma/#operation/userSummary) | `user:read:summary:master` |
| [Delete user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulersDelete) | `user:delete:scheduler`, `user:delete:scheduler:admin` |
| [Delete user schedulers](/docs/api/rest/reference/user/ma/#operation/userSchedulersDelete) | `user:delete:scheduler:master` |
| [Get a user presence status](/docs/api/rest/reference/user/methods/#operation/getUserPresenceStatus) | `user:read:presence_status`, `user:read:presence_status:admin` |
| [List user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulers) | `user:read:list_schedulers`, `user:read:list_schedulers:admin` |
| [List user schedulers](/docs/api/rest/reference/user/ma/#operation/userSchedulers) | `user:read:list_schedulers:master` |
| [Delete a user assistant](/docs/api/rest/reference/user/methods/#operation/userAssistantDelete) | `user:delete:assistant`, `user:delete:assistant:admin` |
| [Delete a user assistant](/docs/api/rest/reference/user/ma/#operation/userAssistantDelete) | `user:delete:assistant:master` |
| [Delete user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistantsDelete) | `user:delete:assistant`, `user:delete:assistant:admin` |
| [Delete user assistants](/docs/api/rest/reference/user/ma/#operation/userAssistantsDelete) | `user:delete:assistant:master` |
| [List user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistants) | `user:read:list_assistants`, `user:read:list_assistants:admin` |
| [List user assistants](/docs/api/rest/reference/user/ma/#operation/userAssistants) | `user:read:list_assistants:master` |
| [Delete a user](/docs/api/rest/reference/user/methods/#operation/userDelete) | `user:delete:user`, `user:delete:user:admin` |
| [Delete a user](/docs/api/rest/reference/user/ma/#operation/userDelete) | `user:delete:user:master` |
| [Get the user's ZAK](/docs/api/rest/reference/user/methods/#operation/userZak) | `user:read:zak`, `user:read:zak:admin` |
| [Update a user's email](/docs/api/rest/reference/user/methods/#operation/userEmailUpdate) | `user:update:email`, `user:update:email:admin` |
| [Update a user's email](/docs/api/rest/reference/user/ma/#operation/userEmailUpdate) | `user:update:email:master` |
| [List users](/docs/api/rest/reference/user/methods/#operation/users) | `user:read:list_users:admin` |
| [List users](/docs/api/rest/reference/user/ma/#operation/users) | `user:read:list_users:master` |
| [Revoke a user's SSO token](/docs/api/rest/reference/user/methods/#operation/userSSOTokenDelete) | `user:delete:token`, `user:delete:token:admin` |
| [Revoke a user's SSO token](/docs/api/rest/reference/user/ma/#operation/userSSOTokenDelete) | `user:delete:token:master` |
| [Update a user](/docs/api/rest/reference/user/methods/#operation/userUpdate) | `user:update:user`, `user:update:user:admin` |
| [Update a user](/docs/api/rest/reference/user/ma/#operation/userUpdate) | `user:update:user:master` |
| [Delete Virtual Background files](/docs/api/rest/reference/user/methods/#operation/delUserVB) | `user:delete:virtual_background_files`, `user:delete:virtual_background_files:admin` |
| [Delete Virtual Background files](/docs/api/rest/reference/user/ma/#operation/delUserVB) | `user:delete:virtual_background_files:master` |
| [Upload Virtual Background files](/docs/api/rest/reference/user/methods/#operation/uploadVBuser) | `user:write:virtual_background_files`, `user:write:virtual_background_files:admin` |
| [Upload Virtual Background files](/docs/api/rest/reference/user/ma/#operation/uploadVBuser) | `user:write:virtual_background_files:master` |
| [Get a user's token](/docs/api/rest/reference/user/methods/#operation/userToken) | `user:read:token`, `user:read:token:admin` |
| [Get a user's token](/docs/api/rest/reference/user/ma/#operation/userToken) | `user:read:token:master` |
| [Bulk update features for users](/docs/api/rest/reference/user/methods/#operation/bulkUpdateFeature) | `user:write:feature:admin` |
| [Bulk update features for users](/docs/api/rest/reference/user/ma/#operation/bulkUpdateFeature) | `user:write:feature:master` |
| [Update user settings](/docs/api/rest/reference/user/methods/#operation/userSettingsUpdate) | `user:update:settings`, `user:update:settings:admin` |
| [Update user settings](/docs/api/rest/reference/user/ma/#operation/userSettingsUpdate) | `user:update:settings:master` |
| [Create users](/docs/api/rest/reference/user/methods/#operation/userCreate) | `user:write:user:admin` |
| [Create users](/docs/api/rest/reference/user/ma/#operation/userCreate) | `user:write:user:master` |
| [Get collaboration device detail](/docs/api/rest/reference/user/methods/#operation/getCollaborationDevice) | `user:read:collaboration_device`, `user:read:collaboration_device:admin` |
| [Check a user's PM room](/docs/api/rest/reference/user/methods/#operation/userVanityName) | `user:read:pm_room`, `user:read:pm_room:admin` |
| [Update a user's password](/docs/api/rest/reference/user/methods/#operation/userPassword) | `user:update:password`, `user:update:password:admin` |
| [Update a user's password](/docs/api/rest/reference/user/ma/#operation/userPassword) | `user:update:password:master` |
| [Check a user email](/docs/api/rest/reference/user/methods/#operation/userEmail) | `user:read:email`, `user:read:email:admin` |

## Zoom Video Management

### Channels

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update channel](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/UpdateVideoChannel) | `video_mgmt:update:channel`, `video_mgmt:update:channel:admin` |
| [List channels](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/listVideoChannels) | `video_mgmt:read:list_channels`, `video_mgmt:read:list_channels:admin` |
| [Get channel details](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/getChannelDetail) | `video_mgmt:read:channel`, `video_mgmt:read:channel:admin` |
| [Channel actions](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/channelActions) | `video_mgmt:update:channel`, `video_mgmt:update:channel:admin` |
| [Create a channel](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/createChannel) | `video_mgmt:write:channel`, `video_mgmt:write:channel:admin` |
| [Delete channel](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/DeleteChannel) | `video_mgmt:delete:channel`, `video_mgmt:delete:channel:admin` |

### Permissions

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List channel permissions](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/listChannelPermissions) | `video_mgmt:read:list_permissions`, `video_mgmt:read:list_permissions:admin` |
| [Update channel permissions](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/updateChannelPermissions) | `video_mgmt:update:permissions`, `video_mgmt:update:permissions:admin` |
| [Create channel permissions](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/createChannelPermissions) | `video_mgmt:write:permissions`, `video_mgmt:write:permissions:admin` |
| [Delete channel permissions](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/DeleteChannelPermissions) | `video_mgmt:delete:permissions`, `video_mgmt:delete:permissions:admin` |

### Playlists

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Delete playlist](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/DeletePlaylist) | `video_mgmt:delete:playlist`, `video_mgmt:delete:playlist:admin` |
| [Add channel playlists](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/AddChannelPlaylists) | `video_mgmt:write:channel_playlists`, `video_mgmt:write:channel_playlists:admin` |
| [List playlists](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/ListPlaylists) | `video_mgmt:read:list_playlists`, `video_mgmt:read:list_playlists:admin` |
| [List channel playlists](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/ListChannelPlaylists) | `video_mgmt:read:list_channel_playlists`, `video_mgmt:read:list_channel_playlists:admin` |
| [Create a playlist](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/createPlaylist) | `video_mgmt:write:playlist`, `video_mgmt:write:playlist:admin` |
| [Delete channel playlists](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/DeleteChannelPlaylists) | `video_mgmt:delete:channel_playlists`, `video_mgmt:delete:channel_playlists:admin` |
| [Update playlist](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/UpdatePlaylist) | `video_mgmt:update:playlist`, `video_mgmt:update:playlist:admin` |

### Videos

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List playlist videos](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/ListPlaylistVideos) | `video_mgmt:read:list_playlist_videos`, `video_mgmt:read:list_playlist_videos:admin` |
| [Delete playlist videos](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/DeletePlaylistVideos) | `video_mgmt:delete:playlist_videos`, `video_mgmt:delete:playlist_videos:admin` |
| [Add playlist videos](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/AddPlaylistVideos) | `video_mgmt:write:playlist_videos`, `video_mgmt:write:playlist_videos:admin` |
| [List all videos](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/ListAllVideos) | `video_mgmt:read:list_videos`, `video_mgmt:read:list_videos:admin` |
| [Add channel videos](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/AddChannelVideos) | `video_mgmt:write:channel_videos`, `video_mgmt:write:channel_videos:admin` |
| [List channel videos](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/ListChannelVideos) | `video_mgmt:read:list_channel_videos`, `video_mgmt:read:list_channel_videos:admin` |
| [Delete channel videos](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/DeleteChannelVideos) | `video_mgmt:delete:channel_videos`, `video_mgmt:delete:channel_videos:admin` |

### files

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Upload file for video management](/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/uploadVODtFile) | `video_mgmt:write:file`, `video_mgmt:write:file:admin` |
