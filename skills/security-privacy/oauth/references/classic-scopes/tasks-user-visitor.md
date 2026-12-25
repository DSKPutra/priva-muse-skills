# Classic OAuth Scopes — Tasks, Tracking Fields, User, Visitor Management

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## Tasks
### tasks:delete

Delete user's task(s)

**Associated APIs:**

- [Delete a task](/docs/api/rest/reference/Tasks/methods/#operation/deleteTask)

### tasks:delete:admin

Delete account's task(s)

**Associated APIs:**

- [Delete a task](/docs/api/rest/reference/Tasks/methods/#operation/deleteTask)

### tasks:read

Get user’s task(s)

**Associated APIs:**

- [Get task details](/docs/api/rest/reference/Tasks/methods/#operation/getTaskDetail)
- [List tasks](/docs/api/rest/reference/Tasks/methods/#operation/getMyTasks)

### tasks:read:admin

Get account's task(s)

**Associated APIs:**

- [List tasks](/docs/api/rest/reference/Tasks/methods/#operation/getMyTasks)
- [Get task details](/docs/api/rest/reference/Tasks/methods/#operation/getTaskDetail)

### tasks:write

Update or trash tasks

**Associated APIs:**

- [Create a new task](/docs/api/rest/reference/Tasks/methods/#operation/createTask)
- [Update task fields](/docs/api/rest/reference/Tasks/methods/#operation/updateTask)

### tasks:write:admin

Management the account's task

**Associated APIs:**

- [Update task fields](/docs/api/rest/reference/Tasks/methods/#operation/updateTask)

### tasks_assignee:read

View task's assignee(s)

**Associated APIs:**

- [Get assignees of a task](/docs/api/rest/reference/Tasks/methods/#operation/GetAssigneesOfATask)

### tasks_assignee:read:admin

View account's task assignees

**Associated APIs:**

- [Get assignees of a task](/docs/api/rest/reference/Tasks/methods/#operation/GetAssigneesOfATask)

### tasks_assignee:write

Add or remove task's assignee

**Associated APIs:**

- [Add assignees to a task](/docs/api/rest/reference/Tasks/methods/#operation/addTasksAssignees)
- [Remove Assignee from task](/docs/api/rest/reference/Tasks/methods/#operation/removeTaskAssignee)

### tasks_assignee:write:admin

Add or update task's assignees

**Associated APIs:**

- [Remove Assignee from task](/docs/api/rest/reference/Tasks/methods/#operation/removeTaskAssignee)
- [Add assignees to a task](/docs/api/rest/reference/Tasks/methods/#operation/addTasksAssignees)

### tasks_collaborator:read

View user's task collaborator information

**Associated APIs:**

- [Get collaborators of a task](/docs/api/rest/reference/Tasks/methods/#operation/Getcollaboratorsofatask)

### tasks_collaborator:read:admin

View account's task collaborators

**Associated APIs:**

- [Get collaborators of a task](/docs/api/rest/reference/Tasks/methods/#operation/Getcollaboratorsofatask)

### tasks_collaborator:write

Add or update task's collaborator

**Associated APIs:**

- [Remove collaborator from task](/docs/api/rest/reference/Tasks/methods/#operation/removeTaskCollaborator)
- [Add collaborators to a task](/docs/api/rest/reference/Tasks/methods/#operation/addTasksCollaborators)

### tasks_collaborator:write:admin

View and update account's task collaborator information

**Associated APIs:**

- [Remove collaborator from task](/docs/api/rest/reference/Tasks/methods/#operation/removeTaskCollaborator)
- [Add collaborators to a task](/docs/api/rest/reference/Tasks/methods/#operation/addTasksCollaborators)

### tasks_comment:read

Read user's task comment

**Associated APIs:**

- [Get a task's comments](/docs/api/rest/reference/Tasks/methods/#operation/GetAV1TasksComment)

### tasks_comment:read:admin

View account's task comment

**Associated APIs:**

- [Get a task's comments](/docs/api/rest/reference/Tasks/methods/#operation/GetAV1TasksComment)

### tasks_comment:write

Manage and view the user's task comments

**Associated APIs:**

- [Add a comment to task](/docs/api/rest/reference/Tasks/methods/#operation/addComment)
- [Delete a task's comment](/docs/api/rest/reference/Tasks/methods/#operation/DeleteTaskComment)

### tasks_comment:write:admin

View and manage account's task comment.

**Associated APIs:**

- [Delete a task's comment](/docs/api/rest/reference/Tasks/methods/#operation/DeleteTaskComment)
- [Add a comment to task](/docs/api/rest/reference/Tasks/methods/#operation/addComment)

## TrackingField
### tracking_fields:master

View and manage sub account user tracking fields

**Associated APIs:**

- [Update a tracking field](/docs/api/rest/reference/zoom-api/ma/#operation/trackingfieldUpdate)
- [Get a tracking field](/docs/api/rest/reference/zoom-api/ma/#operation/trackingfieldGet)
- [Create a tracking field](/docs/api/rest/reference/zoom-api/ma/#operation/trackingfieldCreate)
- [List tracking fields](/docs/api/rest/reference/zoom-api/ma/#operation/trackingfieldList)
- [Delete a tracking field](/docs/api/rest/reference/zoom-api/ma/#operation/trackingfieldDelete)

### tracking_fields:read:admin

View all users' tracking fields

**Associated APIs:**

- [List tracking fields](/docs/api/rest/reference/zoom-api/methods/#operation/trackingfieldList)
- [Get a tracking field](/docs/api/rest/reference/zoom-api/methods/#operation/trackingfieldGet)

### tracking_fields:write:admin

View and manage all users' tracking fields

**Associated APIs:**

- [Create a tracking field](/docs/api/rest/reference/zoom-api/methods/#operation/trackingfieldCreate)
- [Update a tracking field](/docs/api/rest/reference/zoom-api/methods/#operation/trackingfieldUpdate)
- [Delete a tracking field](/docs/api/rest/reference/zoom-api/methods/#operation/trackingfieldDelete)

## User
### user:master

View and manage sub account's user information

**Associated APIs:**

- [Update user settings](/docs/api/rest/reference/user/ma/#operation/userSettingsUpdate)
- [Delete user assistants](/docs/api/rest/reference/user/ma/#operation/userAssistantsDelete)
- [Get user permissions](/docs/api/rest/reference/user/ma/#operation/userPermission)
- [Update a user](/docs/api/rest/reference/user/ma/#operation/userUpdate)
- [Get a user](/docs/api/rest/reference/user/ma/#operation/user)
- [Revoke a user's SSO token](/docs/api/rest/reference/user/ma/#operation/userSSOTokenDelete)
- [Delete a user assistant](/docs/api/rest/reference/user/ma/#operation/userAssistantDelete)
- [Get user summary](/docs/api/rest/reference/user/ma/#operation/userSummary)
- [List users](/docs/api/rest/reference/user/ma/#operation/users)
- [Update a user's email](/docs/api/rest/reference/user/ma/#operation/userEmailUpdate)
- [Delete a user](/docs/api/rest/reference/user/ma/#operation/userDelete)
- [Delete a user's profile picture](/docs/api/rest/reference/user/ma/#operation/userPictureDelete)
- [List user schedulers](/docs/api/rest/reference/user/ma/#operation/userSchedulers)
- [Get user settings](/docs/api/rest/reference/user/ma/#operation/userSettings)
- [Delete a scheduler](/docs/api/rest/reference/user/ma/#operation/userSchedulerDelete)
- [Upload Virtual Background files](/docs/api/rest/reference/user/ma/#operation/uploadVBuser)
- [Add assistants](/docs/api/rest/reference/user/ma/#operation/userAssistantCreate)
- [Bulk update features for users](/docs/api/rest/reference/user/ma/#operation/bulkUpdateFeature)
- [Upload a user's profile picture](/docs/api/rest/reference/user/ma/#operation/userPicture)
- [Delete user schedulers](/docs/api/rest/reference/user/ma/#operation/userSchedulersDelete)
- [Get a user's token](/docs/api/rest/reference/user/ma/#operation/userToken)
- [Update user status](/docs/api/rest/reference/user/ma/#operation/userStatus)
- [Delete Virtual Background files](/docs/api/rest/reference/user/ma/#operation/delUserVB)
- [Create users](/docs/api/rest/reference/user/ma/#operation/userCreate)
- [Update a user's password](/docs/api/rest/reference/user/ma/#operation/userPassword)
- [List user assistants](/docs/api/rest/reference/user/ma/#operation/userAssistants)
- [Switch a user's account](/docs/api/rest/reference/user/ma/#operation/SwitchAUser'sAccount)

### user:read

View your user information

**Associated APIs:**

- [Check a user's PM room](/docs/api/rest/reference/user/methods/#operation/userVanityName)
- [Get user summary](/docs/api/rest/reference/user/methods/#operation/userSummary)
- [List users](/docs/api/rest/reference/user/methods/#operation/users)
- [Get a user presence status](/docs/api/rest/reference/user/methods/#operation/getUserPresenceStatus)
- [List user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulers)
- [List a user's collaboration devices](/docs/api/rest/reference/user/methods/#operation/listCollaborationDevices)
- [Get meeting summary templates](/docs/api/rest/reference/user/methods/#operation/Getmeetingsummarytemplates)
- [Get a user](/docs/api/rest/reference/user/methods/#operation/user)
- [Check a user email](/docs/api/rest/reference/user/methods/#operation/userEmail)
- [Get user permissions](/docs/api/rest/reference/user/methods/#operation/userPermission)
- [Get user settings](/docs/api/rest/reference/user/methods/#operation/userSettings)
- [Get collaboration device detail](/docs/api/rest/reference/user/methods/#operation/getCollaborationDevice)
- [Get Meeting Template detail](/docs/api/rest/reference/user/methods/#operation/getUserMeetingTemplates)
- [List user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistants)
- [Get a user's token](/docs/api/rest/reference/user/methods/#operation/userToken)

### user:read:admin

View all user information

**Associated APIs:**

- [Get a user's token](/docs/api/rest/reference/user/methods/#operation/userToken)
- [Get a user presence status](/docs/api/rest/reference/user/methods/#operation/getUserPresenceStatus)
- [List users](/docs/api/rest/reference/user/methods/#operation/users)
- [Get user settings](/docs/api/rest/reference/user/methods/#operation/userSettings)
- [Get collaboration device detail](/docs/api/rest/reference/user/methods/#operation/getCollaborationDevice)
- [Get a user](/docs/api/rest/reference/user/methods/#operation/user)
- [List a user's collaboration devices](/docs/api/rest/reference/user/methods/#operation/listCollaborationDevices)
- [List user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistants)
- [List user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulers)
- [Get user summary](/docs/api/rest/reference/user/methods/#operation/userSummary)
- [Get user permissions](/docs/api/rest/reference/user/methods/#operation/userPermission)
- [Get Meeting Template detail](/docs/api/rest/reference/user/methods/#operation/getUserMeetingTemplates)
- [Check a user's PM room](/docs/api/rest/reference/user/methods/#operation/userVanityName)
- [Get meeting summary templates](/docs/api/rest/reference/user/methods/#operation/Getmeetingsummarytemplates)
- [Check a user email](/docs/api/rest/reference/user/methods/#operation/userEmail)

### user:write

View and manage your user information

**Associated APIs:**

- [Update a user's presence status](/docs/api/rest/reference/user/methods/#operation/updatePresenceStatus)
- [List user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistants)
- [Add assistants](/docs/api/rest/reference/user/methods/#operation/userAssistantCreate)
- [Get collaboration device detail](/docs/api/rest/reference/user/methods/#operation/getCollaborationDevice)
- [Delete a user assistant](/docs/api/rest/reference/user/methods/#operation/userAssistantDelete)
- [Get a user](/docs/api/rest/reference/user/methods/#operation/user)
- [Delete user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistantsDelete)
- [Update a user's password](/docs/api/rest/reference/user/methods/#operation/userPassword)
- [Check a user's PM room](/docs/api/rest/reference/user/methods/#operation/userVanityName)
- [Create users](/docs/api/rest/reference/user/methods/#operation/userCreate)
- [Get a user's token](/docs/api/rest/reference/user/methods/#operation/userToken)
- [Bulk update features for users](/docs/api/rest/reference/user/methods/#operation/bulkUpdateFeature)
- [Delete Virtual Background files](/docs/api/rest/reference/user/methods/#operation/delUserVB)
- [Delete user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulersDelete)
- [List users](/docs/api/rest/reference/user/methods/#operation/users)
- [Get user summary](/docs/api/rest/reference/user/methods/#operation/userSummary)
- [Update user status](/docs/api/rest/reference/user/methods/#operation/userStatus)
- [List a user's collaboration devices](/docs/api/rest/reference/user/methods/#operation/listCollaborationDevices)
- [Upload a user's profile picture](/docs/api/rest/reference/user/methods/#operation/userPicture)
- [Get user permissions](/docs/api/rest/reference/user/methods/#operation/userPermission)
- [List user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulers)
- [Update user settings](/docs/api/rest/reference/user/methods/#operation/userSettingsUpdate)
- [Delete a user's profile picture](/docs/api/rest/reference/user/methods/#operation/userPictureDelete)
- [Check a user email](/docs/api/rest/reference/user/methods/#operation/userEmail)
- [Upload Virtual Background files](/docs/api/rest/reference/user/methods/#operation/uploadVBuser)
- [Delete a user](/docs/api/rest/reference/user/methods/#operation/userDelete)
- [Delete a scheduler](/docs/api/rest/reference/user/methods/#operation/userSchedulerDelete)
- [Get user settings](/docs/api/rest/reference/user/methods/#operation/userSettings)
- [Update a user](/docs/api/rest/reference/user/methods/#operation/userUpdate)
- [Revoke a user's SSO token](/docs/api/rest/reference/user/methods/#operation/userSSOTokenDelete)
- [Update a user's email](/docs/api/rest/reference/user/methods/#operation/userEmailUpdate)

### user:write:admin

View users information and manage users

**Associated APIs:**

- [List user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistants)
- [Update a user's presence status](/docs/api/rest/reference/user/methods/#operation/updatePresenceStatus)
- [Delete a user's profile picture](/docs/api/rest/reference/user/methods/#operation/userPictureDelete)
- [Check a user email](/docs/api/rest/reference/user/methods/#operation/userEmail)
- [Create users](/docs/api/rest/reference/user/methods/#operation/userCreate)
- [Delete Virtual Background files](/docs/api/rest/reference/user/methods/#operation/delUserVB)
- [Get a user's token](/docs/api/rest/reference/user/methods/#operation/userToken)
- [Delete a user](/docs/api/rest/reference/user/methods/#operation/userDelete)
- [Delete a user assistant](/docs/api/rest/reference/user/methods/#operation/userAssistantDelete)
- [Check a user's PM room](/docs/api/rest/reference/user/methods/#operation/userVanityName)
- [Get user settings](/docs/api/rest/reference/user/methods/#operation/userSettings)
- [Delete user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulersDelete)
- [Get user summary](/docs/api/rest/reference/user/methods/#operation/userSummary)
- [Update user status](/docs/api/rest/reference/user/methods/#operation/userStatus)
- [Update a user's email](/docs/api/rest/reference/user/methods/#operation/userEmailUpdate)
- [Update a user's password](/docs/api/rest/reference/user/methods/#operation/userPassword)
- [Bulk update features for users](/docs/api/rest/reference/user/methods/#operation/bulkUpdateFeature)
- [Revoke a user's SSO token](/docs/api/rest/reference/user/methods/#operation/userSSOTokenDelete)
- [Upload Virtual Background files](/docs/api/rest/reference/user/methods/#operation/uploadVBuser)
- [Get user permissions](/docs/api/rest/reference/user/methods/#operation/userPermission)
- [Update a user](/docs/api/rest/reference/user/methods/#operation/userUpdate)
- [Get collaboration device detail](/docs/api/rest/reference/user/methods/#operation/getCollaborationDevice)
- [Update user settings](/docs/api/rest/reference/user/methods/#operation/userSettingsUpdate)
- [Delete a scheduler](/docs/api/rest/reference/user/methods/#operation/userSchedulerDelete)
- [Delete user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistantsDelete)
- [Add assistants](/docs/api/rest/reference/user/methods/#operation/userAssistantCreate)
- [List a user's collaboration devices](/docs/api/rest/reference/user/methods/#operation/listCollaborationDevices)
- [Get a user](/docs/api/rest/reference/user/methods/#operation/user)
- [List users](/docs/api/rest/reference/user/methods/#operation/users)
- [List user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulers)
- [Upload a user's profile picture](/docs/api/rest/reference/user/methods/#operation/userPicture)

### user_info:read

View user info

**Associated APIs:**

- [Get a user](/docs/api/rest/reference/user/methods/#operation/user)

### user_profile

View your profile information

**Associated APIs:**

- [Get a user's token](/docs/api/rest/reference/user/methods/#operation/userToken)
- [List user schedulers](/docs/api/rest/reference/user/methods/#operation/userSchedulers)
- [Get user permissions](/docs/api/rest/reference/user/methods/#operation/userPermission)
- [Get a user](/docs/api/rest/reference/user/methods/#operation/user)
- [List user assistants](/docs/api/rest/reference/user/methods/#operation/userAssistants)

### user_zak:read

View user’s zak token

**Associated APIs:**

- [Get the user's ZAK](/docs/api/rest/reference/user/methods/#operation/userZak)

## Visitor Management
### visitor_management:read

View visitor management information

**Associated APIs:**

- [Get a list of visitors by location](/docs/api/rest/reference/zoom-rooms/methods/#operation/invitationList)
- [Invitation details by invitationID](/docs/api/rest/reference/zoom-rooms/methods/#operation/getInvitation)

### visitor_management:write

Update visitor management information

**Associated APIs:**

- [Delete an Invitation](/docs/api/rest/reference/zoom-rooms/methods/#operation/deleteInvitation)
- [Update an invitation](/docs/api/rest/reference/zoom-rooms/methods/#operation/updateInvitation)
- [Check in a visitor](/docs/api/rest/reference/zoom-rooms/methods/#operation/checkinVisitor)

### visitor_management:write:admin

Update visitor management information

**Associated APIs:**

- [Send an invitation](/docs/api/rest/reference/zoom-rooms/methods/#operation/createInvitation)
