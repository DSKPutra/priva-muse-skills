# Classic OAuth Scopes — Zoom AIC, Zoom Account, Zoom Auto Dialer, Zoom Clips, Zoom Docs, Zoom Events

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## Zoom AIC
### aic_archive:read:admin

View all user's AIC archive files

## Zoom Account
### data_request:read:admin

Allows viewing and downloading data request information

**Associated APIs:**

- [Get download link for data access request file](/docs/api/rest/reference/account/methods/#operation/DownloadfilesfromDataRequest)
- [List data request history](/docs/api/rest/reference/account/methods/#operation/GetDataRequestsHistory)
- [List downloadable files for export data request](/docs/api/rest/reference/account/methods/#operation/GetDownloadableFilesforDataRequest)

### data_request:write:admin

Allows creation and modification of data requests

**Associated APIs:**

- [Create data (export/deletion) request](/docs/api/rest/reference/account/methods/#operation/CreateDataAccessRequest)
- [List downloadable files for export data request](/docs/api/rest/reference/account/methods/#operation/GetDownloadableFilesforDataRequest)
- [Get download link for data access request file](/docs/api/rest/reference/account/methods/#operation/DownloadfilesfromDataRequest)
- [List data request history](/docs/api/rest/reference/account/methods/#operation/GetDataRequestsHistory)
- [Cancel data deletion request](/docs/api/rest/reference/account/methods/#operation/CancelDataRequest)

## Zoom Auto Dialer
### dialer:read:admin

View Dialer

### dialer:write:admin

Manage Dialer

## Zoom Clips
### clips:read:master

view your subAccount clips info

**Associated APIs:**

- [List all clips](/docs/api/rest/reference/clips/ma/#operation/GetUserClips)

## Zoom Docs
### docs:read

Get basic info of the file

**Associated APIs:**

- [Get metadata of a file](/docs/api/rest/reference/Docs/methods/#operation/QueryFileMetadata)
- [List all children of a file](/docs/api/rest/reference/Docs/methods/#operation/ListAllChildren)

### docs:write

Edit basic info of a file

**Associated APIs:**

- [Create a new file](/docs/api/rest/reference/Docs/methods/#operation/CreateDoc)
- [Modify metadata of a file](/docs/api/rest/reference/Docs/methods/#operation/ModifyMetadata)

## Zoom Events
### zoom_events_access_links:read

View event's Access Link

**Associated APIs:**

- [Get event access link](/docs/api/rest/reference/event/methods/#operation/GetEventAccessLink)
- [List event access links](/docs/api/rest/reference/event/methods/#operation/getEventAccessLinks)

### zoom_events_access_links:read:admin

View event's Access Link

**Associated APIs:**

- [Get event access link](/docs/api/rest/reference/event/methods/#operation/GetEventAccessLink)
- [List event access links](/docs/api/rest/reference/event/methods/#operation/getEventAccessLinks)

### zoom_events_access_links:write

View and Manage Zoom Event's access links

**Associated APIs:**

- [Create event access link](/docs/api/rest/reference/event/methods/#operation/createEventAccessLink)
- [Update event access](/docs/api/rest/reference/event/methods/#operation/updateEventAccess)
- [Delete event access link](/docs/api/rest/reference/event/methods/#operation/deleteEventAccessLink)

### zoom_events_access_links:write:admin

View and Manage Zoom Event's access links

**Associated APIs:**

- [Create event access link](/docs/api/rest/reference/event/methods/#operation/createEventAccessLink)
- [Update event access](/docs/api/rest/reference/event/methods/#operation/updateEventAccess)
- [Delete event access link](/docs/api/rest/reference/event/methods/#operation/deleteEventAccessLink)

### zoom_events_attendee_actions:read

View attendee actions performed by host for an event/session

**Associated APIs:**

- [List session attendee actions](/docs/api/rest/reference/event/methods/#operation/ListSessionAttendeeActions)
- [List event attendee actions](/docs/api/rest/reference/event/methods/#operation/ListEventAttendeeActions)

### zoom_events_attendee_actions:read:admin

View attendee actions performed by host for an event/session

**Associated APIs:**

- [List event attendee actions](/docs/api/rest/reference/event/methods/#operation/ListEventAttendeeActions)
- [List session attendee actions](/docs/api/rest/reference/event/methods/#operation/ListSessionAttendeeActions)

### zoom_events_attendee_actions:write

View and manage attendee actions performed by host for an event/session

**Associated APIs:**

- [Update event attendee actions](/docs/api/rest/reference/event/methods/#operation/UpdateEventAttendeeActions)
- [Update session attendee actions](/docs/api/rest/reference/event/methods/#operation/UpdateSessionAttendeeActions)

### zoom_events_attendee_actions:write:admin

View and manage attendee actions performed by host for an event/session

**Associated APIs:**

- [Update session attendee actions](/docs/api/rest/reference/event/methods/#operation/UpdateSessionAttendeeActions)
- [Update event attendee actions](/docs/api/rest/reference/event/methods/#operation/UpdateEventAttendeeActions)

### zoom_events_basic:read

View your Zoom events

**Associated APIs:**

- [List events](/docs/api/rest/reference/event/methods/#operation/getEvents)
- [Get an event](/docs/api/rest/reference/event/methods/#operation/getEventInfo)

### zoom_events_basic:read:admin

View all events information

**Associated APIs:**

- [Get an event](/docs/api/rest/reference/event/methods/#operation/getEventInfo)
- [List events](/docs/api/rest/reference/event/methods/#operation/getEvents)

### zoom_events_basic:write

Manage your Zoom events

**Associated APIs:**

- [Delete an event](/docs/api/rest/reference/event/methods/#operation/deleteEvent)
- [Event actions](/docs/api/rest/reference/event/methods/#operation/EventActions)
- [Update an event](/docs/api/rest/reference/event/methods/#operation/updateEvent)
- [Create an event](/docs/api/rest/reference/event/methods/#operation/createEvent)

### zoom_events_basic:write:admin

View and manage events information

**Associated APIs:**

- [Update an event](/docs/api/rest/reference/event/methods/#operation/updateEvent)
- [Create an event](/docs/api/rest/reference/event/methods/#operation/createEvent)
- [Event actions](/docs/api/rest/reference/event/methods/#operation/EventActions)
- [Delete an event](/docs/api/rest/reference/event/methods/#operation/deleteEvent)

### zoom_events_coeditor:write

View and manage coeditor information

**Associated APIs:**

- [Add or remove event co-editors](/docs/api/rest/reference/event/methods/#operation/coeditoractions)

### zoom_events_coeditor:write:admin

View and manage coeditor information

**Associated APIs:**

- [Add or remove event co-editors](/docs/api/rest/reference/event/methods/#operation/coeditoractions)

### zoom_events_coeditors:read

View Zoom event coeditors information

**Associated APIs:**

- [List coeditors](/docs/api/rest/reference/event/methods/#operation/getCoEditors)

### zoom_events_coeditors:read:admin

View Zoom events coeditor information

**Associated APIs:**

- [List coeditors](/docs/api/rest/reference/event/methods/#operation/getCoEditors)

### zoom_events_email:read

View emails for an event

**Associated APIs:**

- [List event email types](/docs/api/rest/reference/event/methods/#operation/listEmailTypes)
- [List event emails sent status](/docs/api/rest/reference/event/methods/#operation/listEmailSentStatuses)

### zoom_events_email:read:admin

View emails for an event

**Associated APIs:**

- [List event email types](/docs/api/rest/reference/event/methods/#operation/listEmailTypes)
- [List event emails sent status](/docs/api/rest/reference/event/methods/#operation/listEmailSentStatuses)

### zoom_events_exhibitors:read

View exhibitor information for an event

**Associated APIs:**

- [Get an exhibitor](/docs/api/rest/reference/event/methods/#operation/getExhibitorInfo)
- [List sponsor tiers](/docs/api/rest/reference/event/methods/#operation/ListSponsorTiers)
- [List exhibitors](/docs/api/rest/reference/event/methods/#operation/getExhibitors)

### zoom_events_exhibitors:read:admin

View exhibitor information for an event

**Associated APIs:**

- [Get an exhibitor](/docs/api/rest/reference/event/methods/#operation/getExhibitorInfo)
- [List sponsor tiers](/docs/api/rest/reference/event/methods/#operation/ListSponsorTiers)
- [List exhibitors](/docs/api/rest/reference/event/methods/#operation/getExhibitors)

### zoom_events_exhibitors:write

View and manage exhibitor information for an event

**Associated APIs:**

- [Create an exhibitor](/docs/api/rest/reference/event/methods/#operation/createExhibitor)
- [Delete an exhibitor](/docs/api/rest/reference/event/methods/#operation/deleteExhibitor)
- [Update exhibitor for an event](/docs/api/rest/reference/event/methods/#operation/updateExhibitor)

### zoom_events_exhibitors:write:admin

View and manage exhibitor information for an event

**Associated APIs:**

- [Create an exhibitor](/docs/api/rest/reference/event/methods/#operation/createExhibitor)
- [Update exhibitor for an event](/docs/api/rest/reference/event/methods/#operation/updateExhibitor)
- [Delete an exhibitor](/docs/api/rest/reference/event/methods/#operation/deleteExhibitor)

### zoom_events_file:write

zoom events file upload

**Associated APIs:**

- [Upload events file](/docs/api/rest/reference/event/methods/#operation/uploadEventFile)
- [Upload events multipart files](/docs/api/rest/reference/event/methods/#operation/uploadMultipartEventFile)
- [Initiate and complete the multipart file upload](/docs/api/rest/reference/event/methods/#operation/initiateAndCompleteAEventMultipartUpload.)

### zoom_events_file:write:admin

zoom events file upload account level

**Associated APIs:**

- [Upload events file](/docs/api/rest/reference/event/methods/#operation/uploadEventFile)
- [Upload events multipart files](/docs/api/rest/reference/event/methods/#operation/uploadMultipartEventFile)
- [Initiate and complete the multipart file upload](/docs/api/rest/reference/event/methods/#operation/initiateAndCompleteAEventMultipartUpload.)

### zoom_events_hub:write

Update Zoom Events hub configuration

**Associated APIs:**

- [Creates a new hub host](/docs/api/rest/reference/event/methods/#operation/createHubHost)
- [Remove hub host](/docs/api/rest/reference/event/methods/#operation/deleteHubHost)

### zoom_events_hub:write:admin

Update Zoom Events hub information

**Associated APIs:**

- [Remove hub host](/docs/api/rest/reference/event/methods/#operation/deleteHubHost)
- [Creates a new hub host](/docs/api/rest/reference/event/methods/#operation/createHubHost)

### zoom_events_hubs:read

View all hubs information

**Associated APIs:**

- [List hubs](/docs/api/rest/reference/event/methods/#operation/getHubList)
- [List hub Hosts](/docs/api/rest/reference/event/methods/#operation/gethubhostList)
- [List hub videos](/docs/api/rest/reference/event/methods/#operation/ListHubVideos)

### zoom_events_hubs:read:admin

View all hubs information

**Associated APIs:**

- [List hubs](/docs/api/rest/reference/event/methods/#operation/getHubList)
- [List hub videos](/docs/api/rest/reference/event/methods/#operation/ListHubVideos)
- [List hub Hosts](/docs/api/rest/reference/event/methods/#operation/gethubhostList)

### zoom_events_registrants:read

View event registrants information

**Associated APIs:**

- [List session attendees](/docs/api/rest/reference/event/methods/#operation/getSessionAttendeeList)
- [List registrants](/docs/api/rest/reference/event/methods/#operation/getRegistrants)

### zoom_events_registrants:read:admin

View event registrants information

**Associated APIs:**

- [List registrants](/docs/api/rest/reference/event/methods/#operation/getRegistrants)
- [List session attendees](/docs/api/rest/reference/event/methods/#operation/getSessionAttendeeList)

### zoom_events_reports:read

View Zoom events report

**Associated APIs:**

- [Get session attendance report](/docs/api/rest/reference/event/methods/#operation/SessionAttendanceReport)
- [Get custom report](/docs/api/rest/reference/event/methods/#operation/getCustomEventReport)
- [Get chat transcripts report](/docs/api/rest/reference/event/methods/#operation/ChatTranscriptsReport)
- [Get event survey report](/docs/api/rest/reference/event/methods/#operation/EventSurveyReportApi)
- [Get event attendance (Live or Lobby) report](/docs/api/rest/reference/event/methods/#operation/EventAttendanceReport)
- [Get event registrations report](/docs/api/rest/reference/event/methods/#operation/EventRegistrationsReport)

### zoom_events_reports:read:admin

View Zoom events reports

**Associated APIs:**

- [Get event registrations report](/docs/api/rest/reference/event/methods/#operation/EventRegistrationsReport)
- [Get chat transcripts report](/docs/api/rest/reference/event/methods/#operation/ChatTranscriptsReport)
- [Get event survey report](/docs/api/rest/reference/event/methods/#operation/EventSurveyReportApi)
- [Get custom report](/docs/api/rest/reference/event/methods/#operation/getCustomEventReport)
- [Get event attendance (Live or Lobby) report](/docs/api/rest/reference/event/methods/#operation/EventAttendanceReport)
- [Get session attendance report](/docs/api/rest/reference/event/methods/#operation/SessionAttendanceReport)

### zoom_events_sessions:read

View event session information

**Associated APIs:**

- [List session reservations](/docs/api/rest/reference/event/methods/#operation/ListSessionReservations)
- [Get ticket session join token by Event ID and Session ID](/docs/api/rest/reference/event/methods/#operation/getSessionJoinToken)
- [List session interpreters](/docs/api/rest/reference/event/methods/#operation/getSessionInterpreterList)
- [Get the session information](/docs/api/rest/reference/event/methods/#operation/getEventSessionInfo)
- [List sessions](/docs/api/rest/reference/event/methods/#operation/getEventSessionList)
- [List session polls](/docs/api/rest/reference/event/methods/#operation/getSessionPolls)
- [Get session livestream configuration](/docs/api/rest/reference/event/methods/#operation/getSessionLivestreamConfiguration)

### zoom_events_sessions:read:admin

View event session information

**Associated APIs:**

- [Get session livestream configuration](/docs/api/rest/reference/event/methods/#operation/getSessionLivestreamConfiguration)
- [Get ticket session join token by Event ID and Session ID](/docs/api/rest/reference/event/methods/#operation/getSessionJoinToken)
- [List session interpreters](/docs/api/rest/reference/event/methods/#operation/getSessionInterpreterList)
- [List session polls](/docs/api/rest/reference/event/methods/#operation/getSessionPolls)
- [Get the session information](/docs/api/rest/reference/event/methods/#operation/getEventSessionInfo)
- [List session reservations](/docs/api/rest/reference/event/methods/#operation/ListSessionReservations)
- [List sessions](/docs/api/rest/reference/event/methods/#operation/getEventSessionList)

### zoom_events_sessions:write

View and manage event session information

**Associated APIs:**

- [Create or update session polls](/docs/api/rest/reference/event/methods/#operation/updateSessionPolls)
- [Update a session](/docs/api/rest/reference/event/methods/#operation/updateEventSession)
- [Add session reservations](/docs/api/rest/reference/event/methods/#operation/AddSessionReservations)
- [Delete session reservations](/docs/api/rest/reference/event/methods/#operation/DeleteSessionReservations)
- [Update session livestream configuration](/docs/api/rest/reference/event/methods/#operation/UpdateSessionLivestreamConfiguration)
- [Delete a session](/docs/api/rest/reference/event/methods/#operation/deleteEventSession)
- [Create a session](/docs/api/rest/reference/event/methods/#operation/createEventSession)
- [Create or update session interpreters](/docs/api/rest/reference/event/methods/#operation/updateSessionInterpreters)

### zoom_events_sessions:write:admin

View and manage event session information

**Associated APIs:**

- [Create or update session polls](/docs/api/rest/reference/event/methods/#operation/updateSessionPolls)
- [Add session reservations](/docs/api/rest/reference/event/methods/#operation/AddSessionReservations)
- [Delete a session](/docs/api/rest/reference/event/methods/#operation/deleteEventSession)
- [Create a session](/docs/api/rest/reference/event/methods/#operation/createEventSession)
- [Update session livestream configuration](/docs/api/rest/reference/event/methods/#operation/UpdateSessionLivestreamConfiguration)
- [Delete session reservations](/docs/api/rest/reference/event/methods/#operation/DeleteSessionReservations)
- [Update a session](/docs/api/rest/reference/event/methods/#operation/updateEventSession)
- [Create or update session interpreters](/docs/api/rest/reference/event/methods/#operation/updateSessionInterpreters)

### zoom_events_speakers:read

View event speaker information

**Associated APIs:**

- [List speakers](/docs/api/rest/reference/event/methods/#operation/getSpeakers)
- [Get a speaker](/docs/api/rest/reference/event/methods/#operation/getSpeaker)

### zoom_events_speakers:read:admin

View event speaker information

**Associated APIs:**

- [List speakers](/docs/api/rest/reference/event/methods/#operation/getSpeakers)
- [Get a speaker](/docs/api/rest/reference/event/methods/#operation/getSpeaker)

### zoom_events_speakers:write

Manage event speaker information

**Associated APIs:**

- [Create a speaker](/docs/api/rest/reference/event/methods/#operation/createSpeaker)
- [Update a speaker](/docs/api/rest/reference/event/methods/#operation/updateSpeaker)
- [Delete a speaker](/docs/api/rest/reference/event/methods/#operation/deleteSpeaker)

### zoom_events_speakers:write:admin

Manage event speaker information

**Associated APIs:**

- [Create a speaker](/docs/api/rest/reference/event/methods/#operation/createSpeaker)
- [Delete a speaker](/docs/api/rest/reference/event/methods/#operation/deleteSpeaker)
- [Update a speaker](/docs/api/rest/reference/event/methods/#operation/updateSpeaker)

### zoom_events_ticket_types:read

View all event ticket types

**Associated APIs:**

- [List ticket types](/docs/api/rest/reference/event/methods/#operation/getEventTicketTypes)
- [List registration questions for ticket type](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForTicketType)
- [List registration questions for an event](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForEvent)

### zoom_events_ticket_types:read:admin

View all event ticket types

**Associated APIs:**

- [List ticket types](/docs/api/rest/reference/event/methods/#operation/getEventTicketTypes)
- [List registration questions for an event](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForEvent)
- [List registration questions for ticket type](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForTicketType)

### zoom_events_ticket_types:write

View and manage event ticket types

**Associated APIs:**

- [Create an event ticket type](/docs/api/rest/reference/event/methods/#operation/createTicketType)
- [Update registration questions for an event](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForEvent)
- [Update ticket type for an event](/docs/api/rest/reference/event/methods/#operation/updateTicketType)
- [Delete a ticket type](/docs/api/rest/reference/event/methods/#operation/deleteEventTicketType)
- [Update registration questions for ticket type](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForTicketType)

### zoom_events_ticket_types:write:admin

View and manage event ticket types

**Associated APIs:**

- [Update ticket type for an event](/docs/api/rest/reference/event/methods/#operation/updateTicketType)
- [Update registration questions for an event](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForEvent)
- [Create an event ticket type](/docs/api/rest/reference/event/methods/#operation/createTicketType)
- [Update registration questions for ticket type](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForTicketType)
- [Delete a ticket type](/docs/api/rest/reference/event/methods/#operation/deleteEventTicketType)

### zoom_events_tickets:read

View event tickets and event ticket details

**Associated APIs:**

- [Get a ticket](/docs/api/rest/reference/event/methods/#operation/getTicketDetails)
- [List tickets](/docs/api/rest/reference/event/methods/#operation/getTickets)

### zoom_events_tickets:read:admin

View event tickets information

**Associated APIs:**

- [Get a ticket](/docs/api/rest/reference/event/methods/#operation/getTicketDetails)
- [List tickets](/docs/api/rest/reference/event/methods/#operation/getTickets)

### zoom_events_tickets:write

Create event tickets

**Associated APIs:**

- [Create tickets](/docs/api/rest/reference/event/methods/#operation/createTickets)
- [Delete a ticket](/docs/api/rest/reference/event/methods/#operation/deleteTicket)
- [Update ticket](/docs/api/rest/reference/event/methods/#operation/Updateticket)

### zoom_events_tickets:write:admin

View and manage event tickets information

**Associated APIs:**

- [Delete a ticket](/docs/api/rest/reference/event/methods/#operation/deleteTicket)
- [Create tickets](/docs/api/rest/reference/event/methods/#operation/createTickets)
- [Update ticket](/docs/api/rest/reference/event/methods/#operation/Updateticket)

### zoom_events_vod_channels:read

View on-demand video channels

**Associated APIs:**

- [Get VOD channel details](/docs/api/rest/reference/event/methods/#operation/getVODChannelDetail)
- [List VOD channel videos](/docs/api/rest/reference/event/methods/#operation/ListVODChannelVideos)
- [List channels](/docs/api/rest/reference/event/methods/#operation/getVODChannels)

### zoom_events_vod_channels:read:admin

View on-demand video channels

**Associated APIs:**

- [List channels](/docs/api/rest/reference/event/methods/#operation/getVODChannels)
- [List VOD channel videos](/docs/api/rest/reference/event/methods/#operation/ListVODChannelVideos)
- [Get VOD channel details](/docs/api/rest/reference/event/methods/#operation/getVODChannelDetail)

### zoom_events_vod_channels:write

View and manage on-demand video channels

**Associated APIs:**

- [Add VOD channel videos](/docs/api/rest/reference/event/methods/#operation/AddVODChannelVideos)
- [Create VOD channel](/docs/api/rest/reference/event/methods/#operation/createVodChannel)
- [Delete VOD channel video](/docs/api/rest/reference/event/methods/#operation/DeleteVODChannelVideo)
- [VOD channel actions](/docs/api/rest/reference/event/methods/#operation/vodChannelActions)
- [Update VOD channel](/docs/api/rest/reference/event/methods/#operation/UpdateVideoChannel)
- [Delete VOD Channel](/docs/api/rest/reference/event/methods/#operation/DeleteVODChannel)

### zoom_events_vod_channels:write:admin

View and manage on-demand video channels

**Associated APIs:**

- [Update VOD channel](/docs/api/rest/reference/event/methods/#operation/UpdateVideoChannel)
- [Add VOD channel videos](/docs/api/rest/reference/event/methods/#operation/AddVODChannelVideos)
- [Create VOD channel](/docs/api/rest/reference/event/methods/#operation/createVodChannel)
- [Delete VOD channel video](/docs/api/rest/reference/event/methods/#operation/DeleteVODChannelVideo)
- [VOD channel actions](/docs/api/rest/reference/event/methods/#operation/vodChannelActions)
- [Delete VOD Channel](/docs/api/rest/reference/event/methods/#operation/DeleteVODChannel)

### zoom_events_vod_registration:read

Read VOD channel registrations

**Associated APIs:**

- [List VOD Registration](/docs/api/rest/reference/event/methods/#operation/ListVODRegistration)
- [Get VOD Registration Questions](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForVODChannel)

### zoom_events_vod_registration:read:admin

Read VOD channel registration settings

**Associated APIs:**

- [List VOD Registration](/docs/api/rest/reference/event/methods/#operation/ListVODRegistration)
- [Get VOD Registration Questions](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForVODChannel)

### zoom_events_vod_registration:write

Update VOD channel registrations

**Associated APIs:**

- [update VOD channel registration questions](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForVODchannel)
- [VOD channel registration](/docs/api/rest/reference/event/methods/#operation/VODTicketRegistration)

### zoom_events_vod_registration:write:admin

Update VOD channel registrations

**Associated APIs:**

- [update VOD channel registration questions](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForVODchannel)
- [VOD channel registration](/docs/api/rest/reference/event/methods/#operation/VODTicketRegistration)

### zoom_events_vod_reports:read

Zoom Events VOD reports

**Associated APIs:**

- [Get VOD channel registration report](/docs/api/rest/reference/event/methods/#operation/VodChannelReigistration)

### zoom_events_vod_reports:read:admin

Zoom events VOD reports

**Associated APIs:**

- [Get VOD channel registration report](/docs/api/rest/reference/event/methods/#operation/VodChannelReigistration)
