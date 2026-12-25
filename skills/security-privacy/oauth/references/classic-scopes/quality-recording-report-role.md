# Classic OAuth Scopes — Quality Management, Recording, Report, Role

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## QualityManagement
### qm_evaluations:read

Read evaluations

### qm_evaluations:read:admin

Read evaluations

### qm_interactions:read

View interactions

### qm_interactions:read:admin

View interactions

## Recording
### recording:master

View and manage sub account's user recordings

**Associated APIs:**

- [List all recordings](/docs/api/rest/reference/zoom-api/ma/#operation/recordingsList)
- [List archived files](/docs/api/rest/reference/zoom-api/ma/#operation/listArchivedFiles)
- [List an account's recordings](/docs/api/rest/reference/zoom-api/ma/#operation/ListRecordingsOfAnAccount)
- [Delete a recording file for a meeting or webinar](/docs/api/rest/reference/zoom-api/ma/#operation/recordingDeleteOne)
- [Recover meeting recordings](/docs/api/rest/reference/zoom-api/ma/#operation/recordingStatusUpdate)
- [Update registration questions](/docs/api/rest/reference/zoom-api/ma/#operation/recordingRegistrantQuestionUpdate)
- [Create a recording registrant](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRecordingRegistrantCreate)
- [Recover a single recording](/docs/api/rest/reference/zoom-api/ma/#operation/recordingStatusUpdateOne)
- [Get meeting recording settings](/docs/api/rest/reference/zoom-api/ma/#operation/recordingSettingUpdate)
- [Delete meeting or webinar recordings](/docs/api/rest/reference/zoom-api/ma/#operation/recordingDelete)
- [Update a registrant's status](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRecordingRegistrantStatus)
- [Update meeting recording settings](/docs/api/rest/reference/zoom-api/ma/#operation/recordingSettingsUpdate)
- [Get meeting recordings](/docs/api/rest/reference/zoom-api/ma/#operation/recordingGet)
- [List recording registrants](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRecordingRegistrants)
- [Get registration questions](/docs/api/rest/reference/zoom-api/ma/#operation/recordingRegistrantsQuestionsGet)

### recording:read

View your recordings

**Associated APIs:**

- [Get a meeting transcript](/docs/api/rest/reference/zoom-api/methods/#operation/GetMeetingTranscript)
- [Get meeting recordings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingGet)
- [Get registration questions](/docs/api/rest/reference/zoom-api/methods/#operation/recordingRegistrantsQuestionsGet)
- [List recording registrants](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRecordingRegistrants)
- [List all recordings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingsList)
- [Get a meeting's archived files](/docs/api/rest/reference/zoom-api/methods/#operation/getArchivedFiles)
- [Get meeting recording settings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingSettingUpdate)

### recording:read:admin

View all user recordings

**Associated APIs:**

- [Get a meeting transcript](/docs/api/rest/reference/zoom-api/methods/#operation/GetMeetingTranscript)
- [List recording registrants](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRecordingRegistrants)
- [Get meeting recording settings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingSettingUpdate)
- [List all recordings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingsList)
- [List archived files](/docs/api/rest/reference/zoom-api/methods/#operation/listArchivedFiles)
- [Get registration questions](/docs/api/rest/reference/zoom-api/methods/#operation/recordingRegistrantsQuestionsGet)
- [Get archived file statistics](/docs/api/rest/reference/zoom-api/methods/#operation/getArchivedFileStatistics)

### recording:write

View and manage your recordings

**Associated APIs:**

- [Create a recording registrant](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRecordingRegistrantCreate)
- [Update a registrant's status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRecordingRegistrantStatus)
- [Delete a recording file for a meeting or webinar](/docs/api/rest/reference/zoom-api/methods/#operation/recordingDeleteOne)
- [Update an archived file's auto-delete status](/docs/api/rest/reference/zoom-api/methods/#operation/updateArchivedFile)
- [Recover meeting recordings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingStatusUpdate)
- [Update meeting recording settings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingSettingsUpdate)
- [Delete a meeting or webinar transcript](/docs/api/rest/reference/zoom-api/methods/#operation/DeleteMeetingTranscript)
- [Recover a single recording](/docs/api/rest/reference/zoom-api/methods/#operation/recordingStatusUpdateOne)
- [Get a meeting transcript](/docs/api/rest/reference/zoom-api/methods/#operation/GetMeetingTranscript)
- [Delete meeting or webinar recordings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingDelete)
- [Update registration questions](/docs/api/rest/reference/zoom-api/methods/#operation/recordingRegistrantQuestionUpdate)

### recording:write:admin

View and manage all user recordings

**Associated APIs:**

- [Recover a single recording](/docs/api/rest/reference/zoom-api/methods/#operation/recordingStatusUpdateOne)
- [Delete meeting or webinar recordings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingDelete)
- [Update an archived file's auto-delete status](/docs/api/rest/reference/zoom-api/methods/#operation/updateArchivedFile)
- [Update registration questions](/docs/api/rest/reference/zoom-api/methods/#operation/recordingRegistrantQuestionUpdate)
- [Create a recording registrant](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRecordingRegistrantCreate)
- [Update meeting recording settings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingSettingsUpdate)
- [Delete a meeting's archived files](/docs/api/rest/reference/zoom-api/methods/#operation/deleteArchivedFiles)
- [Update a registrant's status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRecordingRegistrantStatus)
- [Delete a recording file for a meeting or webinar](/docs/api/rest/reference/zoom-api/methods/#operation/recordingDeleteOne)
- [Recover meeting recordings](/docs/api/rest/reference/zoom-api/methods/#operation/recordingStatusUpdate)
- [Get a meeting transcript](/docs/api/rest/reference/zoom-api/methods/#operation/GetMeetingTranscript)
- [Delete a meeting or webinar transcript](/docs/api/rest/reference/zoom-api/methods/#operation/DeleteMeetingTranscript)

## Report
### report:master

View sub account's report data

**Associated APIs:**

- [Get webinar participant reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportWebinarParticipants)
- [Get meeting reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportMeetings)
- [Get webinar Q&A report](/docs/api/rest/reference/zoom-api/ma/#operation/reportWebinarQA)
- [Get telephone reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportTelephone)
- [Get operation logs report](/docs/api/rest/reference/zoom-api/ma/#operation/reportOperationLogs)
- [Get remote support report](/docs/api/rest/reference/zoom-api/ma/#operation/Getremotesupportreport)
- [Get sign In / sign out activity report](/docs/api/rest/reference/zoom-api/ma/#operation/reportSignInSignOutActivities)
- [Get webinar poll reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportWebinarPolls)
- [Get upcoming events reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportUpcomingEvents)
- [Get a meeting activities report](/docs/api/rest/reference/zoom-api/ma/#operation/reportMeetingactivitylogs)
- [Get cloud recording usage report](/docs/api/rest/reference/zoom-api/ma/#operation/reportCloudRecording)
- [Get meeting Q&A report](/docs/api/rest/reference/zoom-api/ma/#operation/reportMeetingQA)
- [Get daily usage report](/docs/api/rest/reference/zoom-api/ma/#operation/reportDaily)
- [Get webinar detail reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportWebinarDetails)
- [Get billing invoice reports](/docs/api/rest/reference/zoom-api/ma/#operation/getBillingInvoicesReports)
- [Get meeting poll reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportMeetingPolls)
- [Get meeting participant reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportMeetingParticipants)
- [Get history meeting and webinar list](/docs/api/rest/reference/zoom-api/ma/#operation/Gethistorymeetingandwebinarlist)
- [Get billing reports](/docs/api/rest/reference/zoom-api/ma/#operation/getBillingReport)
- [Get meeting survey report](/docs/api/rest/reference/zoom-api/ma/#operation/reportMeetingSurvey)
- [Get meeting detail reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportMeetingDetails)
- [Get active or inactive host reports](/docs/api/rest/reference/zoom-api/ma/#operation/reportUsers)

### report:read:admin

View report data

**Associated APIs:**

- [Get upcoming events reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportUpcomingEvents)
- [Get meeting detail reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportMeetingDetails)
- [Get sign In / sign out activity report](/docs/api/rest/reference/zoom-api/methods/#operation/reportSignInSignOutActivities)
- [Get remote support report](/docs/api/rest/reference/zoom-api/methods/#operation/Getremotesupportreport)
- [Get billing reports](/docs/api/rest/reference/zoom-api/methods/#operation/getBillingReport)
- [Get meeting survey report](/docs/api/rest/reference/zoom-api/methods/#operation/reportMeetingSurvey)
- [Get daily usage report](/docs/api/rest/reference/zoom-api/methods/#operation/reportDaily)
- [Get billing invoice reports](/docs/api/rest/reference/zoom-api/methods/#operation/getBillingInvoicesReports)
- [Get webinar Q&A report](/docs/api/rest/reference/zoom-api/methods/#operation/reportWebinarQA)
- [Get active or inactive host reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportUsers)
- [Get meeting participant reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportMeetingParticipants)
- [Get meeting poll reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportMeetingPolls)
- [Get webinar survey report](/docs/api/rest/reference/zoom-api/methods/#operation/reportWebinarSurvey)
- [Get webinar detail reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportWebinarDetails)
- [Get telephone reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportTelephone)
- [Get history meeting and webinar list](/docs/api/rest/reference/zoom-api/methods/#operation/Gethistorymeetingandwebinarlist)
- [Get meeting Q&A report](/docs/api/rest/reference/zoom-api/methods/#operation/reportMeetingQA)
- [Get webinar participant reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportWebinarParticipants)
- [Get cloud recording usage report](/docs/api/rest/reference/zoom-api/methods/#operation/reportCloudRecording)
- [Get meeting reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportMeetings)
- [Get webinar poll reports](/docs/api/rest/reference/zoom-api/methods/#operation/reportWebinarPolls)
- [Get a meeting activities report](/docs/api/rest/reference/zoom-api/methods/#operation/reportMeetingactivitylogs)
- [Get operation logs report](/docs/api/rest/reference/zoom-api/methods/#operation/reportOperationLogs)

### report_chat:read:admin

View your team chat history report

**Associated APIs:**

- [Get chat message reports](/docs/api/rest/reference/chat/methods/#operation/reportChatMessages)
- [Get chat sessions reports](/docs/api/rest/reference/chat/methods/#operation/reportChatSessions)

### zva_report:read:admin

View zva engagements

**Associated APIs:**

- [Get ZVA transcripts](/docs/api/rest/reference/virtual-agent/methods/#operation/GetZVATranscripts)
- [Get ZVA variable details](/docs/api/rest/reference/virtual-agent/methods/#operation/GetZVAengagementvariabledetails)
- [Get ZVA query details](/docs/api/rest/reference/virtual-agent/methods/#operation/GetZVAQueryDetails)
- [Get ZVA Surveys](/docs/api/rest/reference/virtual-agent/methods/#operation/GetZVASurveys)
- [Get ZVA engagements](/docs/api/rest/reference/virtual-agent/methods/#operation/GetZVAEngagements)

## Role
### role:master

View and manage sub account user roles

**Associated APIs:**

- [Assign a role](/docs/api/rest/reference/account/ma/#operation/AddRoleMembers)
- [Get role information](/docs/api/rest/reference/account/ma/#operation/getRoleInformation)
- [Create a role](/docs/api/rest/reference/account/ma/#operation/createRole)
- [Update role information](/docs/api/rest/reference/account/ma/#operation/updateRole)
- [List members in a role](/docs/api/rest/reference/account/ma/#operation/roleMembers)
- [List roles](/docs/api/rest/reference/account/ma/#operation/roles)
- [Unassign a role](/docs/api/rest/reference/account/ma/#operation/roleMemberDelete)
- [Delete a role](/docs/api/rest/reference/account/ma/#operation/deleteRole)

### role:read:admin

View all user roles

**Associated APIs:**

- [List members in a role](/docs/api/rest/reference/account/methods/#operation/roleMembers)
- [List roles](/docs/api/rest/reference/account/methods/#operation/roles)
- [Get role information](/docs/api/rest/reference/account/methods/#operation/getRoleInformation)

### role:write:admin

View and manage all user roles

**Associated APIs:**

- [List roles](/docs/api/rest/reference/account/methods/#operation/roles)
- [Update role information](/docs/api/rest/reference/account/methods/#operation/updateRole)
- [Delete a role](/docs/api/rest/reference/account/methods/#operation/deleteRole)
- [Unassign a role](/docs/api/rest/reference/account/methods/#operation/roleMemberDelete)
- [Assign a role](/docs/api/rest/reference/account/methods/#operation/AddRoleMembers)
- [Get role information](/docs/api/rest/reference/account/methods/#operation/getRoleInformation)
- [Create a role](/docs/api/rest/reference/account/methods/#operation/createRole)
- [List members in a role](/docs/api/rest/reference/account/methods/#operation/roleMembers)
