# Classic OAuth Scopes — Contacts, Dashboard, Device, Devices (H323), Docs, Group, IM Group, Integration Healthcare

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## Contacts
### contact:read

View current user's contacts

**Associated APIs:**

- [Search company contacts](/docs/api/rest/reference/chat/methods/#operation/searchCompanyContacts)

### contact:read:admin

View all users' contacts

**Associated APIs:**

- [Search company contacts](/docs/api/rest/reference/chat/methods/#operation/searchCompanyContacts)

## Dashboard
### dashboard:master

View sub account's Dashboard data

**Associated APIs:**

- [Get issues of Zoom Rooms](/docs/api/rest/reference/account/ma/#operation/dashboardIssueDetailZoomRoom)
- [List webinars](/docs/api/rest/reference/account/ma/#operation/dashboardWebinars)
- [Get meeting sharing/recording details](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingParticipantShare)
- [Get meeting quality scores](/docs/api/rest/reference/account/ma/#operation/dashboardQuality)
- [List client meeting satisfaction](/docs/api/rest/reference/account/ma/#operation/listMeetingSatisfaction)
- [Get CRC port usage](/docs/api/rest/reference/account/ma/#operation/dashboardCRC)
- [List meeting participants](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingParticipants)
- [Get post meeting feedback](/docs/api/rest/reference/account/ma/#operation/participantFeedback)
- [List meeting participants QoS Summary](/docs/api/rest/reference/qss/ma/#operation/dashboardMeetingParticipantsQOSSummary)
- [Get chat metrics](/docs/api/rest/reference/account/ma/#operation/dashboardChat)
- [Get webinar participant QoS](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarParticipantQOS)
- [Get Zoom Rooms details](/docs/api/rest/reference/account/ma/#operation/dashboardZoomRoom)
- [Get webinar sharing/recording details](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarParticipantShare)
- [Get zoom meetings client feedback](/docs/api/rest/reference/account/ma/#operation/dashboardClientFeedbackDetail)
- [List the client versions](/docs/api/rest/reference/account/ma/#operation/getClientVersions)
- [Get webinar details](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarDetail)
- [Get webinar participants](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarParticipants)
- [List webinar participant QoS](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarParticipantsQOS)
- [List Zoom meetings client feedback](/docs/api/rest/reference/account/ma/#operation/dashboardClientFeedback)
- [List webinar participants QoS Summary](/docs/api/rest/reference/qss/ma/#operation/dashboardWebinarParticipantsQOSSummary)
- [List Zoom Rooms](/docs/api/rest/reference/account/ma/#operation/dashboardZoomRooms)
- [Get meeting participant QoS](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingParticipantQOS)
- [Get meeting details](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingDetail)
- [Get post webinar feedback](/docs/api/rest/reference/account/ma/#operation/participantWebinarFeedback)
- [Get top 25 issues of Zoom Rooms](/docs/api/rest/reference/account/ma/#operation/dashboardZoomRoomIssue)
- [List meeting participants QoS](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingParticipantsQOS)
- [Get top 25 Zoom Rooms with issues](/docs/api/rest/reference/account/ma/#operation/dashboardIssueZoomRoom)

### dashboard:read:admin

View Dashboard data

**Associated APIs:**

- [Get issues of Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardIssueDetailZoomRoom)
- [List webinars](/docs/api/rest/reference/account/methods/#operation/dashboardWebinars)
- [Get meeting sharing/recording details](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantShare)
- [Get meeting quality scores](/docs/api/rest/reference/account/methods/#operation/dashboardQuality)
- [Get webinar participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantQOS)
- [Get chat metrics](/docs/api/rest/reference/account/methods/#operation/dashboardChat)
- [Get top 25 issues of Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRoomIssue)
- [Get meeting participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantQOS)
- [List Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRooms)
- [List meeting participants QoS Summary](/docs/api/rest/reference/qss/methods/#operation/dashboardMeetingParticipantsQOSSummary)
- [List meeting participants](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipants)
- [Get CRC port usage](/docs/api/rest/reference/account/methods/#operation/dashboardCRC)
- [List webinar participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantsQOS)
- [List Zoom meetings client feedback](/docs/api/rest/reference/account/methods/#operation/dashboardClientFeedback)
- [List webinar participants QoS Summary](/docs/api/rest/reference/qss/methods/#operation/dashboardWebinarParticipantsQOSSummary)
- [List the client versions](/docs/api/rest/reference/account/methods/#operation/getClientVersions)
- [Get webinar details](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarDetail)
- [Get webinar participants](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipants)
- [List meetings](/docs/api/rest/reference/account/methods/#operation/dashboardMeetings)
- [Get post webinar feedback](/docs/api/rest/reference/account/methods/#operation/participantWebinarFeedback)
- [Get meeting details](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingDetail)
- [Get Zoom Rooms details](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRoom)
- [Get webinar sharing/recording details](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantShare)
- [Get zoom meetings client feedback](/docs/api/rest/reference/account/methods/#operation/dashboardClientFeedbackDetail)
- [List meeting participants QoS](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantsQOS)
- [Get top 25 Zoom Rooms with issues](/docs/api/rest/reference/account/methods/#operation/dashboardIssueZoomRoom)
- [Get post meeting feedback](/docs/api/rest/reference/account/methods/#operation/participantFeedback)
- [List client meeting satisfaction](/docs/api/rest/reference/account/methods/#operation/listMeetingSatisfaction)

### dashboard_crc:read:admin

View all users' usage statistics of CRC

**Associated APIs:**

- [Get CRC port usage](/docs/api/rest/reference/account/methods/#operation/dashboardCRC)

### dashboard_home:read:admin

View overview of usage statistics for Meetings and Zoom Rooms

**Associated APIs:**

- [Get issues of Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardIssueDetailZoomRoom)
- [Get top 25 Zoom Rooms with issues](/docs/api/rest/reference/account/methods/#operation/dashboardIssueZoomRoom)
- [List client meeting satisfaction](/docs/api/rest/reference/account/methods/#operation/listMeetingSatisfaction)
- [List Zoom meetings client feedback](/docs/api/rest/reference/account/methods/#operation/dashboardClientFeedback)
- [Get zoom meetings client feedback](/docs/api/rest/reference/account/methods/#operation/dashboardClientFeedbackDetail)
- [Get meeting quality scores](/docs/api/rest/reference/account/methods/#operation/dashboardQuality)
- [List the client versions](/docs/api/rest/reference/account/methods/#operation/getClientVersions)

### dashboard_im:read:admin

View all users' usage statistics of team chat messages and message types

**Associated APIs:**

- [Get chat metrics](/docs/api/rest/reference/account/methods/#operation/dashboardChat)

### dashboard_meetings:read:admin

View all users' meetings information on Dashboard

**Associated APIs:**

- [List meeting participants QoS Summary](/docs/api/rest/reference/qss/methods/#operation/dashboardMeetingParticipantsQOSSummary)
- [List meeting participants QoS](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantsQOS)
- [List meeting participants](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipants)
- [Get post meeting feedback](/docs/api/rest/reference/account/methods/#operation/participantFeedback)
- [Get meeting sharing/recording details](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantShare)
- [List meetings](/docs/api/rest/reference/account/methods/#operation/dashboardMeetings)
- [Get meeting details](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingDetail)
- [Get meeting participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantQOS)

### dashboard_webinars:read:admin

View all users' webinar information on Dashboard

**Associated APIs:**

- [Get webinar participants](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipants)
- [Get webinar sharing/recording details](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantShare)
- [List webinars](/docs/api/rest/reference/account/methods/#operation/dashboardWebinars)
- [List webinar participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantsQOS)
- [Get webinar participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantQOS)
- [Get post webinar feedback](/docs/api/rest/reference/account/methods/#operation/participantWebinarFeedback)
- [List webinar participants QoS Summary](/docs/api/rest/reference/qss/methods/#operation/dashboardWebinarParticipantsQOSSummary)
- [Get webinar details](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarDetail)

### dashboard_zr:read:admin

View all users' Zoom Room usage statistics and information

**Associated APIs:**

- [Get Zoom Rooms details](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRoom)
- [List Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRooms)
- [Get top 25 issues of Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRoomIssue)

## Device
### device:read:admin

Manage device

**Associated APIs:**

- [Get Zoom Phone Appliance settings by user ID](/docs/api/rest/reference/zoom-api/methods/#operation/GetZpaDeviceListProfileSettingOfaUser)
- [Get device detail](/docs/api/rest/reference/zoom-api/methods/#operation/getDevice)
- [Get ZPA version info](/docs/api/rest/reference/zoom-api/methods/#operation/GetZpaVersioninfo)
- [Get ZDM group info](/docs/api/rest/reference/zoom-api/methods/#operation/Getzdmgroupinfo)
- [List devices](/docs/api/rest/reference/zoom-api/methods/#operation/listDevices)

### device:write:admin

View and manage device

**Associated APIs:**

- [Get device detail](/docs/api/rest/reference/zoom-api/methods/#operation/getDevice)
- [Assign a device to a user or commonarea](/docs/api/rest/reference/zoom-api/methods/#operation/Assigndevicetoauser/commonarea)
- [List devices](/docs/api/rest/reference/zoom-api/methods/#operation/listDevices)
- [Delete device](/docs/api/rest/reference/zoom-api/methods/#operation/deleteDevice)
- [Add new device](/docs/api/rest/reference/zoom-api/methods/#operation/addDevice)
- [Assign a device to a group](/docs/api/rest/reference/zoom-api/methods/#operation/assginGroup)
- [Change device](/docs/api/rest/reference/zoom-api/methods/#operation/updateDevice)
- [Upgrade ZPA firmware or app](/docs/api/rest/reference/zoom-api/methods/#operation/UpgradeZpas/app)
- [Delete ZPA device by vendor and mac address](/docs/api/rest/reference/zoom-api/methods/#operation/DeleteZpaDeviceByVendorAndMacAddress)
- [Change device association](/docs/api/rest/reference/zoom-api/methods/#operation/changeDeviceAssociation)

## Devices (H323)
### h323:master

View and manage sub account's H.323 devices

**Associated APIs:**

- [Delete a H.323/SIP device](/docs/api/rest/reference/zoom-api/ma/#operation/deviceDelete)
- [Update a H.323/SIP device](/docs/api/rest/reference/zoom-api/ma/#operation/deviceUpdate)
- [List all H.323/SIP devices](/docs/api/rest/reference/zoom-api/ma/#operation/deviceList)
- [Create a H.323/SIP device](/docs/api/rest/reference/zoom-api/ma/#operation/deviceCreate)

### h323:read:admin

View all users' H.323 devices

**Associated APIs:**

- [List all H.323/SIP devices](/docs/api/rest/reference/zoom-api/methods/#operation/deviceList)

### h323:write:admin

View and manage all users' H.323 devices

**Associated APIs:**

- [Update a H.323/SIP device](/docs/api/rest/reference/zoom-api/methods/#operation/deviceUpdate)
- [Delete a H.323/SIP device](/docs/api/rest/reference/zoom-api/methods/#operation/deviceDelete)
- [Create a H.323/SIP device](/docs/api/rest/reference/zoom-api/methods/#operation/deviceCreate)

## Docs
### docs:delete

Delete a file

**Associated APIs:**

- [Delete a file](/docs/api/rest/reference/Docs/methods/#operation/DeleteFile)

### docs:delete:admin

Delete a file

**Associated APIs:**

- [Delete a file](/docs/api/rest/reference/Docs/methods/#operation/DeleteFile)

### docs:read:admin

Get basic info of the file

**Associated APIs:**

- [List all children of a file](/docs/api/rest/reference/Docs/methods/#operation/ListAllChildren)
- [Get metadata of a file](/docs/api/rest/reference/Docs/methods/#operation/QueryFileMetadata)

### docs:write:admin

Edit basic info of a file

**Associated APIs:**

- [Create a new file](/docs/api/rest/reference/Docs/methods/#operation/CreateDoc)
- [Modify metadata of a file](/docs/api/rest/reference/Docs/methods/#operation/ModifyMetadata)

### docs_file_uploads:write

Create a file upload

**Associated APIs:**

- [Create file upload for docs import or attachments](/docs/api/rest/reference/Docs/methods/#operation/Uploadfilefordocsimportorattachments)

### docs_file_uploads:write:admin

Create a file upload

**Associated APIs:**

- [Create file upload for docs import or attachments](/docs/api/rest/reference/Docs/methods/#operation/Uploadfilefordocsimportorattachments)

### docs_import:read

Get import task status

**Associated APIs:**

- [Get file import status](/docs/api/rest/reference/Docs/methods/#operation/Getdocsfileimportstatus)

### docs_import:read:admin

Get import task status

**Associated APIs:**

- [Get file import status](/docs/api/rest/reference/Docs/methods/#operation/Getdocsfileimportstatus)

### docs_import:write

Create new file by import

**Associated APIs:**

- [Create a new file by import](/docs/api/rest/reference/Docs/methods/#operation/Createanewfilebyimport)

### docs_import:write:admin

Create new file by import

**Associated APIs:**

- [Create a new file by import](/docs/api/rest/reference/Docs/methods/#operation/Createanewfilebyimport)

## Group
### group:master

View and manage sub account's groups

**Associated APIs:**

- [Get locked settings](/docs/api/rest/reference/user/ma/#operation/getGroupLockSettings)
- [Get a group's webinar registration settings](/docs/api/rest/reference/user/ma/#operation/groupSettingsRegistration)
- [Update a group's webinar registration settings](/docs/api/rest/reference/user/ma/#operation/groupSettingsRegistrationUpdate)
- [Update locked settings](/docs/api/rest/reference/user/ma/#operation/groupLockedSettings)
- [List group members](/docs/api/rest/reference/user/ma/#operation/groupMembers)
- [Upload Virtual Background files](/docs/api/rest/reference/user/ma/#operation/uploadGroupVB)
- [Delete a group admin](/docs/api/rest/reference/user/ma/#operation/groupAdminsDelete)
- [Get a group](/docs/api/rest/reference/user/ma/#operation/group)
- [Get a group's settings](/docs/api/rest/reference/user/ma/#operation/getGroupSettings)
- [List group channels](/docs/api/rest/reference/user/ma/#operation/groupChannels)
- [Update a group member](/docs/api/rest/reference/user/ma/#operation/updateAGroupMember)
- [List groups](/docs/api/rest/reference/user/ma/#operation/groups)
- [Create a group](/docs/api/rest/reference/user/ma/#operation/groupCreate)
- [List group admins](/docs/api/rest/reference/user/ma/#operation/groupAdmins)
- [Update a group's settings](/docs/api/rest/reference/user/ma/#operation/updateGroupSettings)
- [Add group members](/docs/api/rest/reference/user/ma/#operation/groupMembersCreate)
- [Delete Virtual Background files](/docs/api/rest/reference/user/ma/#operation/delGroupVB)
- [Add group admins](/docs/api/rest/reference/user/ma/#operation/groupAdminsCreate)
- [Delete a group member](/docs/api/rest/reference/user/ma/#operation/groupMembersDelete)
- [Delete a group](/docs/api/rest/reference/user/ma/#operation/groupDelete)
- [Update a group](/docs/api/rest/reference/user/ma/#operation/groupUpdate)

### group:read:admin

View groups

**Associated APIs:**

- [List group members](/docs/api/rest/reference/user/methods/#operation/groupMembers)
- [List groups](/docs/api/rest/reference/user/methods/#operation/groups)
- [List group admins](/docs/api/rest/reference/user/methods/#operation/groupAdmins)
- [Get a group's webinar registration settings](/docs/api/rest/reference/user/methods/#operation/groupSettingsRegistration)
- [List group channels](/docs/api/rest/reference/user/methods/#operation/groupChannels)
- [Get locked settings](/docs/api/rest/reference/user/methods/#operation/getGroupLockSettings)
- [Get a group's settings](/docs/api/rest/reference/user/methods/#operation/getGroupSettings)
- [Get a group](/docs/api/rest/reference/user/methods/#operation/group)

### group:write:admin

View and manage groups

**Associated APIs:**

- [Get a group](/docs/api/rest/reference/user/methods/#operation/group)
- [Update a group](/docs/api/rest/reference/user/methods/#operation/groupUpdate)
- [List group members](/docs/api/rest/reference/user/methods/#operation/groupMembers)
- [Update a group's webinar registration settings](/docs/api/rest/reference/user/methods/#operation/groupSettingsRegistrationUpdate)
- [Add group members](/docs/api/rest/reference/user/methods/#operation/groupMembersCreate)
- [Delete a group admin](/docs/api/rest/reference/user/methods/#operation/groupAdminsDelete)
- [Get locked settings](/docs/api/rest/reference/user/methods/#operation/getGroupLockSettings)
- [List group admins](/docs/api/rest/reference/user/methods/#operation/groupAdmins)
- [Create a group](/docs/api/rest/reference/user/methods/#operation/groupCreate)
- [Update a group's settings](/docs/api/rest/reference/user/methods/#operation/updateGroupSettings)
- [List groups](/docs/api/rest/reference/user/methods/#operation/groups)
- [Get a group's settings](/docs/api/rest/reference/user/methods/#operation/getGroupSettings)
- [Delete a group](/docs/api/rest/reference/user/methods/#operation/groupDelete)
- [Delete Virtual Background files](/docs/api/rest/reference/user/methods/#operation/delGroupVB)
- [Add group admins](/docs/api/rest/reference/user/methods/#operation/groupAdminsCreate)
- [Upload Virtual Background files](/docs/api/rest/reference/user/methods/#operation/uploadGroupVB)
- [Get a group's webinar registration settings](/docs/api/rest/reference/user/methods/#operation/groupSettingsRegistration)
- [Delete a group member](/docs/api/rest/reference/user/methods/#operation/groupMembersDelete)
- [List group channels](/docs/api/rest/reference/user/methods/#operation/groupChannels)
- [Update a group member](/docs/api/rest/reference/user/methods/#operation/updateAGroupMember)
- [Update locked settings](/docs/api/rest/reference/user/methods/#operation/groupLockedSettings)

## IM Group
### contact_group:read:admin

View all contact group information

**Associated APIs:**

- [List contact groups](/docs/api/rest/reference/user/methods/#operation/contactGroups)
- [List contact group members](/docs/api/rest/reference/user/methods/#operation/contactGroupMembers)

### contact_group:write:admin

Manage all contact group information

**Associated APIs:**

- [Add contact group members](/docs/api/rest/reference/user/methods/#operation/contactGroupMemberAdd)
- [Remove members in a contact group](/docs/api/rest/reference/user/methods/#operation/contactGroupMemberRemove)
- [Get a contact group](/docs/api/rest/reference/user/methods/#operation/contactGroup)
- [Update a contact group](/docs/api/rest/reference/user/methods/#operation/contactGroupUpdate)
- [Delete a contact group](/docs/api/rest/reference/user/methods/#operation/contactGroupDelete)
- [Create a contact group](/docs/api/rest/reference/user/methods/#operation/contactGroupCreate)

### imgroup:master

View and manage sub account's Zoom Team Chat Groups

**Associated APIs:**

- [Retrieve an IM directory group](/docs/api/rest/reference/chat/ma/#operation/imGroup)
- [List IM directory groups](/docs/api/rest/reference/chat/ma/#operation/imGroups)
- [Add IM directory group members](/docs/api/rest/reference/chat/ma/#operation/imGroupMembersCreate)
- [Delete an IM directory group](/docs/api/rest/reference/chat/ma/#operation/imGroupDelete)
- [Update an IM directory group](/docs/api/rest/reference/chat/ma/#operation/imGroupUpdate)
- [Delete IM directory group member](/docs/api/rest/reference/chat/ma/#operation/imGroupMembersDelete)
- [List IM directory group members](/docs/api/rest/reference/chat/ma/#operation/imGroupMembers)
- [Create an IM directory group](/docs/api/rest/reference/chat/ma/#operation/imGroupCreate)

### imgroup:read:admin

View Zoom Team Chat Group information

**Associated APIs:**

- [List IM directory group members](/docs/api/rest/reference/chat/methods/#operation/imGroupMembers)
- [List IM directory groups](/docs/api/rest/reference/chat/methods/#operation/imGroups)
- [Retrieve an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroup)

### imgroup:write:admin

View and manage Zoom Team Chat Groups

**Associated APIs:**

- [Delete an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroupDelete)
- [Create an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroupCreate)
- [Update an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroupUpdate)
- [List IM directory group members](/docs/api/rest/reference/chat/methods/#operation/imGroupMembers)
- [List IM directory groups](/docs/api/rest/reference/chat/methods/#operation/imGroups)
- [Retrieve an IM directory group](/docs/api/rest/reference/chat/methods/#operation/imGroup)
- [Add IM directory group members](/docs/api/rest/reference/chat/methods/#operation/imGroupMembersCreate)
- [Delete IM directory group member](/docs/api/rest/reference/chat/methods/#operation/imGroupMembersDelete)

## Integration Healthcare
### clinical_note:read:admin

Read Clinical Notes

### clinical_note:update:admin

Update Clinical Notes
