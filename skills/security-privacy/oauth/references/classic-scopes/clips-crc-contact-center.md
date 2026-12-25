# Classic OAuth Scopes — Clips, Conference Room Connector, Contact Center

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## Clips
### clips:read

View your clips information

**Associated APIs:**

- [List clip comments](/docs/api/rest/reference/clips/methods/#operation/Listclipcomments)
- [Get collaborators of a clip](/docs/api/rest/reference/clips/methods/#operation/GetClipCollaborators)
- [Download a clip](/docs/api/rest/reference/clips/methods/#operation/downloadClip)
- [Get a clip](/docs/api/rest/reference/clips/methods/#operation/GetClipById)
- [List all clips](/docs/api/rest/reference/clips/methods/#operation/GetUserClips)

### clips:read:admin

View your clips information

**Associated APIs:**

- [List clip comments](/docs/api/rest/reference/clips/methods/#operation/Listclipcomments)
- [Get collaborators of a clip](/docs/api/rest/reference/clips/methods/#operation/GetClipCollaborators)
- [Download a clip](/docs/api/rest/reference/clips/methods/#operation/downloadClip)
- [Transfer task status check](/docs/api/rest/reference/clips/methods/#operation/Transfertaskstatuscheck)
- [Get a clip](/docs/api/rest/reference/clips/methods/#operation/GetClipById)
- [List all clips](/docs/api/rest/reference/clips/methods/#operation/GetUserClips)

### clips:write

Manage your clips information

**Associated APIs:**

- [Delete a clip(soft delete)](/docs/api/rest/reference/clips/methods/#operation/DeleteClip)
- [Remove the collaborator from a clip](/docs/api/rest/reference/clips/methods/#operation/DeleteCollaborator)
- [Initiate and complete the multipart file upload for a clip](/docs/api/rest/reference/clips/methods/#operation/InitiateAndCompleteAClipMultipartUpload.)
- [Upload clip multipart files](/docs/api/rest/reference/clips/methods/#operation/UploadIqMultipartClipFile)
- [Delete a comment](/docs/api/rest/reference/clips/methods/#operation/Deleteacomment)
- [Upload clip file](/docs/api/rest/reference/clips/methods/#operation/UploadClipFile)

### clips:write:admin

Manage your clips information

**Associated APIs:**

- [Transfer clips owner](/docs/api/rest/reference/clips/methods/#operation/Transferclipsowner)
- [Remove the collaborator from a clip](/docs/api/rest/reference/clips/methods/#operation/DeleteCollaborator)
- [Initiate and complete the multipart file upload for a clip](/docs/api/rest/reference/clips/methods/#operation/InitiateAndCompleteAClipMultipartUpload.)
- [Upload clip file](/docs/api/rest/reference/clips/methods/#operation/UploadClipFile)
- [Delete a clip(soft delete)](/docs/api/rest/reference/clips/methods/#operation/DeleteClip)
- [Delete a comment](/docs/api/rest/reference/clips/methods/#operation/Deleteacomment)
- [Upload clip multipart files](/docs/api/rest/reference/clips/methods/#operation/UploadIqMultipartClipFile)

## Conference Room Connector (CRC)
### apiconnector:master

This scope allows an app to view and manage sub account’s API Connector information

**Associated APIs:**

- [List API Connectors](/docs/api/rest/reference/crc/ma/#operation/GetListAPIConnectors)
- [Get an API Connector](/docs/api/rest/reference/crc/ma/#operation/GetAPIConnector)
- [Update an API Connector](/docs/api/rest/reference/crc/ma/#operation/UpdateAPIConnector)
- [Create an API Connector](/docs/api/rest/reference/crc/ma/#operation/CreateAPIConnector)
- [Update an API Connector's private key](/docs/api/rest/reference/crc/ma/#operation/UpdateAPIConnectorPrivateKey)
- [Get an API Connector's private key](/docs/api/rest/reference/crc/ma/#operation/GetanAPIConnector'sprivatekey)
- [Delete an API Connector](/docs/api/rest/reference/crc/ma/#operation/DeleteAPIConnector)

### apiconnector:read:admin

This scope allow an app to view all API Connector information

**Associated APIs:**

- [Get an API Connector](/docs/api/rest/reference/crc/methods/#operation/GetAPIConnector)
- [List API Connectors](/docs/api/rest/reference/crc/methods/#operation/GetListAPIConnectors)
- [Get an API Connector's private key](/docs/api/rest/reference/crc/methods/#operation/GetanAPIConnector'sprivatekey)

### apiconnector:write:admin

This scope allow an app to view and manage all API Connector information

**Associated APIs:**

- [Update an API Connector](/docs/api/rest/reference/crc/methods/#operation/UpdateAPIConnector)
- [Delete an API Connector](/docs/api/rest/reference/crc/methods/#operation/DeleteAPIConnector)
- [Update an API Connector's private key](/docs/api/rest/reference/crc/methods/#operation/UpdateAPIConnectorPrivateKey)
- [Create an API Connector](/docs/api/rest/reference/crc/methods/#operation/CreateAPIConnector)

### crc:master

View and manage sub account's CRC configuration

**Associated APIs:**

- [Get participant identifier code](/docs/api/rest/reference/crc/methods/#operation/get_participant_identifier_code)

### crc:read:admin

View and manage CRC configuration

**Associated APIs:**

- [Get participant identifier code](/docs/api/rest/reference/crc/methods/#operation/get_participant_identifier_code)

### crc_account:master

View and manage all sub account's Cisco/Polycom room account setting

**Associated APIs:**

- [Get Cisco/Polycom Room Account Setting](/docs/api/rest/reference/crc/ma/#operation/getCiscoPolycomRoomAccountSetting)
- [Update Cisco/Polycom Room Account Setting](/docs/api/rest/reference/crc/ma/#operation/UpdateCiscoPolycomRoomAccountSetting)

### crc_account:read:admin

View Cisco/Polycom rooms account setting

**Associated APIs:**

- [Get Cisco/Polycom Room Account Setting](/docs/api/rest/reference/crc/methods/#operation/getCiscoPolycomRoomAccountSetting)

### crc_account:write:admin

View and manage Cisco/Polycom rooms account setting

**Associated APIs:**

- [Update Cisco/Polycom Room Account Setting](/docs/api/rest/reference/crc/methods/#operation/UpdateCiscoPolycomRoomAccountSetting)

### crc_rooms:master

View and manage sub account’s managed Cisco and Polycom rooms information

**Associated APIs:**

- [Delete a room template](/docs/api/rest/reference/crc/ma/#operation/Deletearoomtemplate)
- [Update a Managed Room](/docs/api/rest/reference/crc/ma/#operation/UpdateaManagedRoom)
- [Update a Room Template](/docs/api/rest/reference/crc/ma/#operation/UpdateaRoomTemplate)
- [Create a Managed Room](/docs/api/rest/reference/crc/ma/#operation/CreateaManagedRoom)
- [Get a Managed Room](/docs/api/rest/reference/crc/ma/#operation/GetaManagedRoom)
- [Get a Room Template](/docs/api/rest/reference/crc/ma/#operation/GetaRoomTemplate)
- [List Room Templates](/docs/api/rest/reference/crc/ma/#operation/ListRoomTemplates)
- [Delete a managed room](/docs/api/rest/reference/crc/ma/#operation/Deleteamanagedroom)
- [List Managed Rooms](/docs/api/rest/reference/crc/ma/#operation/ListManagedRooms)
- [Create a Room Template](/docs/api/rest/reference/crc/ma/#operation/CreateaRoomTemplate)

### crc_rooms:read:admin

View all managed Cisco and Polycom rooms information

**Associated APIs:**

- [Get a Room Template](/docs/api/rest/reference/crc/methods/#operation/GetaRoomTemplate)
- [List Managed Rooms](/docs/api/rest/reference/crc/methods/#operation/ListManagedRooms)
- [List Room Templates](/docs/api/rest/reference/crc/methods/#operation/ListRoomTemplates)
- [Get a Managed Room](/docs/api/rest/reference/crc/methods/#operation/GetaManagedRoom)

### crc_rooms:write:admin

View and manage all managed Cisco and Polycom rooms information

**Associated APIs:**

- [Delete a room template](/docs/api/rest/reference/crc/methods/#operation/Deletearoomtemplate)
- [Update a Room Template](/docs/api/rest/reference/crc/methods/#operation/UpdateaRoomTemplate)
- [Create a Room Template](/docs/api/rest/reference/crc/methods/#operation/CreateaRoomTemplate)
- [Create a Managed Room](/docs/api/rest/reference/crc/methods/#operation/CreateaManagedRoom)
- [Delete a managed room](/docs/api/rest/reference/crc/methods/#operation/Deleteamanagedroom)
- [Update a Managed Room](/docs/api/rest/reference/crc/methods/#operation/UpdateaManagedRoom)

## Contact Center
### contact_center_attachment:read:admin

View your contact center attachment information

**Associated APIs:**

- [Get an engagement's attachments](/docs/api/rest/reference/contact-center/methods/#operation/ListAttachments)

### contact_center_flow:write:admin

flow write

**Associated APIs:**

- [Delete a flow](/docs/api/rest/reference/contact-center/methods/#operation/DeleteFlow)
- [Edit a flow](/docs/api/rest/reference/contact-center/methods/#operation/EditFlow)
- [Publish a flow](/docs/api/rest/reference/contact-center/methods/#operation/PublishFlow)
- [Remove flow entry points](/docs/api/rest/reference/contact-center/methods/#operation/RemoveFlowEntryPoints)
- [Import a flow](/docs/api/rest/reference/contact-center/methods/#operation/ImportFlow)
- [Add flow entry points](/docs/api/rest/reference/contact-center/methods/#operation/AddFlowEntryPoints)

### contact_center_messaging:read:admin

Get message

**Associated APIs:**

- [List work item message history](/docs/api/rest/reference/contact-center/methods/#operation/getWorkItemMessageHistory)
- [List email message history](/docs/api/rest/reference/contact-center/methods/#operation/getEmailMessageHistory)
- [List message history](/docs/api/rest/reference/contact-center/methods/#operation/getMessageHistory)

### contact_center_messaging:write:admin

send message

**Associated APIs:**

- [Send a message](/docs/api/rest/reference/contact-center/methods/#operation/SendaMessage)

### contact_center_routing_profile:write:admin

Edit agent routing profile.

**Associated APIs:**

- [Update a consumer routing profile's details](/docs/api/rest/reference/contact-center/methods/#operation/Updateaconsumerroutingprofile'sdetails)
- [Delete an agent routing profile](/docs/api/rest/reference/contact-center/methods/#operation/Deleteanagentroutingprofile)
- [Create an agent routing profile](/docs/api/rest/reference/contact-center/methods/#operation/Createanagentroutingprofile)
- [Update an agent routing profile's details](/docs/api/rest/reference/contact-center/methods/#operation/Updateanagentroutingprofile'sdetails)
- [Delete a consumer routing profile](/docs/api/rest/reference/contact-center/methods/#operation/Deleteaconsumerroutingprofile)
- [Create a consumer routing profile](/docs/api/rest/reference/contact-center/methods/#operation/Createaconsumerroutingprofile)

### contact_center_team:read:admin

View your contact center team information

**Associated APIs:**

- [List teams](/docs/api/rest/reference/contact-center/methods/#operation/listTeams)
- [List team's parent teams](/docs/api/rest/reference/contact-center/methods/#operation/getTeamParentTeams)
- [Get a team](/docs/api/rest/reference/contact-center/methods/#operation/getTeamDetail)
- [List team supervisors](/docs/api/rest/reference/contact-center/methods/#operation/listTeamSupervisors)
- [List a team's child teams](/docs/api/rest/reference/contact-center/methods/#operation/getTeamChildTeams)
- [List team agents](/docs/api/rest/reference/contact-center/methods/#operation/listTeamAgents)

### contact_center_team:write:admin

Manage your contact center team information

**Associated APIs:**

- [Create a team](/docs/api/rest/reference/contact-center/methods/#operation/CreateTeam)
- [Assign team supervisors](/docs/api/rest/reference/contact-center/methods/#operation/assignTeamSupervisors)
- [Assign team agents](/docs/api/rest/reference/contact-center/methods/#operation/assignTeamAgents)
- [Delete a team](/docs/api/rest/reference/contact-center/methods/#operation/deleteTeam)
- [Unassign team agents](/docs/api/rest/reference/contact-center/methods/#operation/unassignTeamAgents)
- [Update a team](/docs/api/rest/reference/contact-center/methods/#operation/Updateateam)
- [Move a team](/docs/api/rest/reference/contact-center/methods/#operation/moveTeam)
- [Unassign team supervisors](/docs/api/rest/reference/contact-center/methods/#operation/unassignTeamSupervisors)

### contact_center_user_template:read:admin

View all contact center user template’s details.

**Associated APIs:**

- [Get a user template](/docs/api/rest/reference/contact-center/methods/#operation/Getanusertemplate)

### contact_center_user_template:write:admin

View and manage all contact center user template's details.

**Associated APIs:**

- [Update a user template](/docs/api/rest/reference/contact-center/methods/#operation/updateAUserTemplate)
- [Create a user template](/docs/api/rest/reference/contact-center/methods/#operation/createAUserTemplate)
- [Delete a user template](/docs/api/rest/reference/contact-center/methods/#operation/deleteAUserTemplate)
