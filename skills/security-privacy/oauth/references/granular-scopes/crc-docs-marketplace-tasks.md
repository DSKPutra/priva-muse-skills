# Granular OAuth Scopes — CRC, Docs, Marketplace, QSS, SCIM, Tasks

Endpoint-to-scope rows captured from https://developers.zoom.us/docs/integrations/oauth-scopes-granular/ . Index, scope format, and captured-data caveats: `../granular-scopes.md`.

## Conference Room Connector (CRC)

### Account

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get Cisco/Polycom Room Account Setting](/docs/api/rest/reference/crc/methods/#operation/getCiscoPolycomRoomAccountSetting) | `crc:read:rooms_account_settings:admin` |
| [Get Cisco/Polycom Room Account Setting](/docs/api/rest/reference/crc/ma/#operation/getCiscoPolycomRoomAccountSetting) | `crc:read:rooms_account_settings:master` |
| [Update Cisco/Polycom Room Account Setting](/docs/api/rest/reference/crc/methods/#operation/UpdateCiscoPolycomRoomAccountSetting) | `crc:update:rooms_account_settings:admin` |
| [Update Cisco/Polycom Room Account Setting](/docs/api/rest/reference/crc/ma/#operation/UpdateCiscoPolycomRoomAccountSetting) | `crc:update:rooms_account_settings:master` |

### Api Connector

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get an API Connector's private key](/docs/api/rest/reference/crc/methods/#operation/GetanAPIConnector'sprivatekey) | `crc:read:apiconnector_private_key:admin` |
| [Get an API Connector's private key](/docs/api/rest/reference/crc/ma/#operation/GetanAPIConnector'sprivatekey) | `crc:read:apiconnector_private_key:master` |
| [Get an API Connector](/docs/api/rest/reference/crc/methods/#operation/GetAPIConnector) | `crc:read:apiconnector:admin` |
| [Get an API Connector](/docs/api/rest/reference/crc/ma/#operation/GetAPIConnector) | `crc:read:apiconnector:master` |
| [List API Connectors](/docs/api/rest/reference/crc/methods/#operation/GetListAPIConnectors) | `crc:read:list_apiconnectors:admin` |
| [List API Connectors](/docs/api/rest/reference/crc/ma/#operation/GetListAPIConnectors) | `crc:read:list_apiconnectors:master` |
| [Delete an API Connector](/docs/api/rest/reference/crc/methods/#operation/DeleteAPIConnector) | `crc:delete:apiconnector:admin` |
| [Delete an API Connector](/docs/api/rest/reference/crc/ma/#operation/DeleteAPIConnector) | `crc:delete:apiconnector:master` |
| [Create an API Connector](/docs/api/rest/reference/crc/methods/#operation/CreateAPIConnector) | `crc:write:apiconnector:admin` |
| [Create an API Connector](/docs/api/rest/reference/crc/ma/#operation/CreateAPIConnector) | `crc:write:apiconnector:master` |
| [Update an API Connector's private key](/docs/api/rest/reference/crc/methods/#operation/UpdateAPIConnectorPrivateKey) | `crc:update:apiconnector_private_key:admin` |
| [Update an API Connector's private key](/docs/api/rest/reference/crc/ma/#operation/UpdateAPIConnectorPrivateKey) | `crc:update:apiconnector_private_key:master` |
| [Update an API Connector](/docs/api/rest/reference/crc/methods/#operation/UpdateAPIConnector) | `crc:update:apiconnector:admin` |
| [Update an API Connector](/docs/api/rest/reference/crc/ma/#operation/UpdateAPIConnector) | `crc:update:apiconnector:master` |

### Cisco/Polycom Rooms

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get a Managed Room](/docs/api/rest/reference/crc/methods/#operation/GetaManagedRoom) | `crc:read:room:admin` |
| [Get a Managed Room](/docs/api/rest/reference/crc/ma/#operation/GetaManagedRoom) | `crc:read:room:master` |
| [Delete a managed room](/docs/api/rest/reference/crc/methods/#operation/Deleteamanagedroom) | `crc:delete:room:admin` |
| [Delete a managed room](/docs/api/rest/reference/crc/ma/#operation/Deleteamanagedroom) | `crc:delete:room:master` |
| [List Managed Rooms](/docs/api/rest/reference/crc/methods/#operation/ListManagedRooms) | `crc:read:list_rooms:admin` |
| [List Managed Rooms](/docs/api/rest/reference/crc/ma/#operation/ListManagedRooms) | `crc:read:list_rooms:master` |
| [Update a Managed Room](/docs/api/rest/reference/crc/methods/#operation/UpdateaManagedRoom) | `crc:update:room:admin` |
| [Update a Managed Room](/docs/api/rest/reference/crc/ma/#operation/UpdateaManagedRoom) | `crc:update:room:master` |
| [Create a Managed Room](/docs/api/rest/reference/crc/methods/#operation/CreateaManagedRoom) | `crc:write:room:admin` |
| [Create a Managed Room](/docs/api/rest/reference/crc/ma/#operation/CreateaManagedRoom) | `crc:write:room:master` |

### Participant

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get participant identifier code](/docs/api/rest/reference/crc/methods/#operation/get_participant_identifier_code) | `crc:read:participant_identifier_code:admin`, `crc:read:participant_identifier_code:master` |

### Room Template

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Delete a room template](/docs/api/rest/reference/crc/methods/#operation/Deletearoomtemplate) | `crc:delete:rooms_template:admin` |
| [Delete a room template](/docs/api/rest/reference/crc/ma/#operation/Deletearoomtemplate) | `crc:delete:rooms_template:master` |
| [List Room Templates](/docs/api/rest/reference/crc/methods/#operation/ListRoomTemplates) | `crc:read:list_rooms_templates:admin` |
| [List Room Templates](/docs/api/rest/reference/crc/ma/#operation/ListRoomTemplates) | `crc:read:list_rooms_templates:master` |
| [Get a Room Template](/docs/api/rest/reference/crc/methods/#operation/GetaRoomTemplate) | `crc:read:rooms_template:admin` |
| [Get a Room Template](/docs/api/rest/reference/crc/ma/#operation/GetaRoomTemplate) | `crc:read:rooms_template:master` |
| [Create a Room Template](/docs/api/rest/reference/crc/methods/#operation/CreateaRoomTemplate) | `crc:write:rooms_template:admin` |
| [Create a Room Template](/docs/api/rest/reference/crc/ma/#operation/CreateaRoomTemplate) | `crc:write:rooms_template:master` |
| [Update a Room Template](/docs/api/rest/reference/crc/methods/#operation/UpdateaRoomTemplate) | `crc:update:rooms_template:admin` |
| [Update a Room Template](/docs/api/rest/reference/crc/ma/#operation/UpdateaRoomTemplate) | `crc:update:rooms_template:master` |

## Docs

### File Management

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Create a new file](/docs/api/rest/reference/Docs/methods/#operation/CreateDoc) | `docs:write:file`, `docs:write:file:admin` |
| [Modify metadata of a file](/docs/api/rest/reference/Docs/methods/#operation/ModifyMetadata) | `docs:update:file`, `docs:update:file:admin` |
| [Get metadata of a file](/docs/api/rest/reference/Docs/methods/#operation/QueryFileMetadata) | `docs:read:file`, `docs:read:file:admin` |
| [List all children of a file](/docs/api/rest/reference/Docs/methods/#operation/ListAllChildren) | `docs:read:list_children`, `docs:read:list_children:admin` |
| [Delete a file](/docs/api/rest/reference/Docs/methods/#operation/DeleteFile) | `docs:delete:file`, `docs:delete:file:admin` |

### File Uploads

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Create file upload for docs import or attachments](/docs/api/rest/reference/Docs/methods/#operation/Uploadfilefordocsimportorattachments) | `docs:write:file_uploads`, `docs:write:file_uploads:admin` |

### Import

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get file import status](/docs/api/rest/reference/Docs/methods/#operation/Getdocsfileimportstatus) | `docs:read:import`, `docs:read:import:admin` |
| [Create a new file by import](/docs/api/rest/reference/Docs/methods/#operation/Createanewfilebyimport) | `docs:write:import`, `docs:write:import:admin` |

## Marketplace

### App

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List apps](/docs/api/rest/reference/marketplace/methods/#operation/ListApps) | `marketplace:read:list_apps:admin` |
| [Get an app's user requests](/docs/api/rest/reference/marketplace/methods/#operation/getAppUserRequests) | `marketplace:read:app_request:admin` |
| [Update app's request status](/docs/api/rest/reference/marketplace/methods/#operation/updateAppRequestStatus) | `marketplace:update:app_request:admin` |
| [Update app pre approval setting](/docs/api/rest/reference/marketplace/methods/#operation/Updateapppreapprovalsetting) | `marketplace:write:app_pre_approve:admin` |
| [Generate Zoom App Deeplink](/docs/api/rest/reference/marketplace/methods/#operation/GenerateZoomAppDeeplink) | `marketplace:write:app_deeplink:admin` |
| [Get user's custom field values](/docs/api/rest/reference/marketplace/methods/#operation/getCustomFieldValues) | `marketplace:read:custom_fields:admin`, `marketplace:read:custom_fields` |
| [Get API call logs](/docs/api/rest/reference/marketplace/methods/#operation/Getapicalllogs) | `marketplace:read:list_api_logs:admin` |
| [Send app notifications](/docs/api/rest/reference/marketplace/methods/#operation/Sendappnotifications) | `marketplace:write:notifications` |
| [Create apps](/docs/api/rest/reference/marketplace/methods/#operation/CreateApps) | `marketplace:write:app`, `marketplace:write:app:admin` |
| [Create apps](/docs/api/rest/reference/marketplace/ma/#operation/CreateApps) | `marketplace:write:app:master` |
| [Get app user entitlements](/docs/api/rest/reference/marketplace/methods/#operation/getAppUserEntitlementRequests) | `marketplace:read:list_user_entitlements`, `marketplace:read:list_user_entitlements:admin` |
| [Get a user's entitlements](/docs/api/rest/reference/marketplace/methods/#operation/getUserEntitlementRequests) | `marketplace:read:list_user_entitlements`, `marketplace:read:list_user_entitlements:admin` |
| [Get information about an app](/docs/api/rest/reference/marketplace/methods/#operation/getAppInfo) | `marketplace:read:app`, `marketplace:read:app:admin` |
| [Add app allow requests for users](/docs/api/rest/reference/marketplace/methods/#operation/AddAppAllowRequestsForUsers) | `marketplace:write:app_request:admin` |
| [Rotate client secret](/docs/api/rest/reference/marketplace/methods/#operation/RotateClientSecret) | `marketplace:update:client_secret` |
| [Get a user's app requests](/docs/api/rest/reference/marketplace/methods/#operation/getUserAppRequests) | `marketplace:read:list_user_app_requests:admin`, `marketplace:read:list_user_app_requests` |
| [Enable or disable user app subscription](/docs/api/rest/reference/marketplace/methods/#operation/Enable/Disableuserappsubscription) | `marketplace:write:app:admin` |
| [Deletes an app](/docs/api/rest/reference/marketplace/methods/#operation/deleteApp) | `marketplace:write:app`, `marketplace:write:app:admin` |

### Manifest

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Export an app manifest from an existing app](/docs/api/rest/reference/marketplace/methods/#operation/getAppManifest) | `marketplace:read:app`, `marketplace:read:app:admin` |
| [Update an app by manifest](/docs/api/rest/reference/marketplace/methods/#operation/updateAppByManifest) | `marketplace:write:app`, `marketplace:write:app:admin` |
| [Validate an app manifest](/docs/api/rest/reference/marketplace/methods/#operation/validatingManifest) | `marketplace:read:app`, `marketplace:read:app:admin` |

## QSS

### Dashboards

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List meeting participants QoS Summary](/docs/api/rest/reference/qss/methods/#operation/dashboardMeetingParticipantsQOSSummary) | `dashboard:read:list_meeting_participants_qos:admin` |
| [List meeting participants QoS Summary](/docs/api/rest/reference/qss/ma/#operation/dashboardMeetingParticipantsQOSSummary) | `dashboard:read:list_meeting_participants_qos:master` |
| [List webinar participants QoS Summary](/docs/api/rest/reference/qss/methods/#operation/dashboardWebinarParticipantsQOSSummary) | `dashboard:read:list_webinar_participants_qos:admin` |
| [List webinar participants QoS Summary](/docs/api/rest/reference/qss/ma/#operation/dashboardWebinarParticipantsQOSSummary) | `dashboard:read:list_webinar_participants_qos:master` |

## SCIM

### Group

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Create a group](/docs/api/rest/reference/scim-api/methods/#operation/groupScim2Create) | `scim2:admin` |
| [List groups](/docs/api/rest/reference/scim-api/methods/#operation/groupSCIM2List) | `scim2:admin` |
| [Delete a group](/docs/api/rest/reference/scim-api/methods/#operation/groupSCIM2Delete) | `scim2:admin` |
| [Get a group](/docs/api/rest/reference/scim-api/methods/#operation/groupSCIM2Get) | `scim2:admin` |
| [Update a group](/docs/api/rest/reference/scim-api/methods/#operation/groupSCIM2Update) | `scim2:admin` |

### User

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Deactivate a user](/docs/api/rest/reference/scim-api/methods/#operation/userADSCIM2Deactivate) | `scim2:admin` |
| [Delete a user](/docs/api/rest/reference/scim-api/methods/#operation/userSCIM2Delete) | `scim2:admin` |
| [Update a user](/docs/api/rest/reference/scim-api/methods/#operation/userSCIM2Update) | `scim2:admin` |
| [Get a user](/docs/api/rest/reference/scim-api/methods/#operation/userSCIM2Get) | `scim2:admin` |
| [Create a user](/docs/api/rest/reference/scim-api/methods/#operation/userScim2Create) | `scim2:admin` |
| [List users](/docs/api/rest/reference/scim-api/methods/#operation/userSCIM2List) | `scim2:admin` |

## Tasks

### Assignee

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Add assignees to a task](/docs/api/rest/reference/Tasks/methods/#operation/addTasksAssignees) | `tasks:write:assignees`, `tasks:write:assignees:admin` |
| [Get assignees of a task](/docs/api/rest/reference/Tasks/methods/#operation/GetAssigneesOfATask) | `tasks:read:assignees`, `tasks:read:assignees:admin` |
| [Remove Assignee from task](/docs/api/rest/reference/Tasks/methods/#operation/removeTaskAssignee) | `tasks:delete:assignees`, `tasks:delete:assignees:admin` |

### Collaborator

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Add collaborators to a task](/docs/api/rest/reference/Tasks/methods/#operation/addTasksCollaborators) | `tasks:write:collaborators`, `tasks:write:collaborators:admin` |
| [Remove collaborator from task](/docs/api/rest/reference/Tasks/methods/#operation/removeTaskCollaborator) | `tasks:delete:collaborator:admin`, `tasks:delete:collaborator` |
| [Get collaborators of a task](/docs/api/rest/reference/Tasks/methods/#operation/Getcollaboratorsofatask) | `tasks:read:list_collaborators`, `tasks:read:list_collaborators:admin` |

### Comment

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Delete a task's comment](/docs/api/rest/reference/Tasks/methods/#operation/DeleteTaskComment) | `tasks:delete:comment:admin`, `tasks:delete:comment` |
| [Get a task's comments](/docs/api/rest/reference/Tasks/methods/#operation/GetAV1TasksComment) | `tasks:read:comments`, `tasks:read:comments:admin` |
| [Add a comment to task](/docs/api/rest/reference/Tasks/methods/#operation/addComment) | `tasks:write:comment:admin`, `tasks:write:comment` |

### Tasks

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update task fields](/docs/api/rest/reference/Tasks/methods/#operation/updateTask) | `tasks:update:task`, `tasks:update:task:admin` |
| [Delete a task](/docs/api/rest/reference/Tasks/methods/#operation/deleteTask) | `tasks:delete:task:admin`, `tasks:delete:task` |
| [Create a new task](/docs/api/rest/reference/Tasks/methods/#operation/createTask) | `tasks:write:task` |
| [Get task details](/docs/api/rest/reference/Tasks/methods/#operation/getTaskDetail) | `tasks:read:task`, `tasks:read:task:admin` |
| [List tasks](/docs/api/rest/reference/Tasks/methods/#operation/getMyTasks) | `tasks:read:list_tasks:admin`, `tasks:read:list_tasks` |
