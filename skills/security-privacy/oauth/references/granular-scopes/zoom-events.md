# Granular OAuth Scopes — Zoom Events

Endpoint-to-scope rows captured from https://developers.zoom.us/docs/integrations/oauth-scopes-granular/ . Index, scope format, and captured-data caveats: `../granular-scopes.md`.

## Zoom Events

### Attendee Actions

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update event attendee actions](/docs/api/rest/reference/event/methods/#operation/UpdateEventAttendeeActions) | `zoom_events:update:batch_attendee_actions`, `zoom_events:update:batch_attendee_actions:admin` |
| [List event attendee actions](/docs/api/rest/reference/event/methods/#operation/ListEventAttendeeActions) | `zoom_events:read:list_attendee_actions`, `zoom_events:read:list_attendee_actions:admin` |
| [List session attendee actions](/docs/api/rest/reference/event/methods/#operation/ListSessionAttendeeActions) | `zoom_events:read:list_session_attendee_actions`, `zoom_events:read:list_session_attendee_actions:admin` |
| [Update session attendee actions](/docs/api/rest/reference/event/methods/#operation/UpdateSessionAttendeeActions) | `zoom_events:update:batch_session_attendee_actions`, `zoom_events:update:batch_session_attendee_actions:admin` |

### Co Editors

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Add or remove event co-editors](/docs/api/rest/reference/event/methods/#operation/coeditoractions) | `zoom_events:write:coeditor`, `zoom_events:write:coeditor:admin` |
| [List coeditors](/docs/api/rest/reference/event/methods/#operation/getCoEditors) | `zoom_events:read:list_coeditors`, `zoom_events:read:list_coeditors:admin` |

### Emails

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List event emails sent status](/docs/api/rest/reference/event/methods/#operation/listEmailSentStatuses) | `zoom_events:read:list_emails_status`, `zoom_events:read:list_emails_status:admin` |
| [List event email types](/docs/api/rest/reference/event/methods/#operation/listEmailTypes) | `zoom_events:read:list_email_types`, `zoom_events:read:list_email_types:admin` |

### Event Access

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List event access links](/docs/api/rest/reference/event/methods/#operation/getEventAccessLinks) | `zoom_events:read:list_access_links`, `zoom_events:read:list_access_links:admin` |
| [Get event access link](/docs/api/rest/reference/event/methods/#operation/GetEventAccessLink) | `zoom_events:read:access_links`, `zoom_events:read:access_links:admin` |
| [Update event access](/docs/api/rest/reference/event/methods/#operation/updateEventAccess) | `zoom_events:update:access_links`, `zoom_events:update:access_links:admin` |
| [Delete event access link](/docs/api/rest/reference/event/methods/#operation/deleteEventAccessLink) | `zoom_events:delete:access_links`, `zoom_events:delete:access_links:admin` |
| [Create event access link](/docs/api/rest/reference/event/methods/#operation/createEventAccessLink) | `zoom_events:write:access_links`, `zoom_events:write:access_links:admin` |

### Events

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List events](/docs/api/rest/reference/event/methods/#operation/getEvents) | `zoom_events:read:list_events`, `zoom_events:read:list_events:admin` |
| [Get an event](/docs/api/rest/reference/event/methods/#operation/getEventInfo) | `zoom_events:read:event`, `zoom_events:read:event:admin` |
| [Delete an event](/docs/api/rest/reference/event/methods/#operation/deleteEvent) | `zoom_events:delete:event`, `zoom_events:delete:event:admin` |
| [Event actions](/docs/api/rest/reference/event/methods/#operation/EventActions) | `zoom_events:write:event`, `zoom_events:write:event:admin` |
| [Update an event](/docs/api/rest/reference/event/methods/#operation/updateEvent) | `zoom_events:update:event`, `zoom_events:update:event:admin` |
| [Create an event](/docs/api/rest/reference/event/methods/#operation/createEvent) | `zoom_events:write:event`, `zoom_events:write:event:admin` |

### Exhibitors

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Create an exhibitor](/docs/api/rest/reference/event/methods/#operation/createExhibitor) | `zoom_events:write:exhibitor`, `zoom_events:write:exhibitor:admin` |
| [List exhibitors](/docs/api/rest/reference/event/methods/#operation/getExhibitors) | `zoom_events:read:list_exhibitors`, `zoom_events:read:list_exhibitors:admin` |
| [Update exhibitor for an event](/docs/api/rest/reference/event/methods/#operation/updateExhibitor) | `zoom_events:update:exhibitor`, `zoom_events:update:exhibitor:admin` |
| [Delete an exhibitor](/docs/api/rest/reference/event/methods/#operation/deleteExhibitor) | `zoom_events:delete:exhibitor`, `zoom_events:delete:exhibitor:admin` |
| [List sponsor tiers](/docs/api/rest/reference/event/methods/#operation/ListSponsorTiers) | `zoom_events:read:list_sponsor_tiers`, `zoom_events:read:list_sponsor_tiers:admin` |
| [Get an exhibitor](/docs/api/rest/reference/event/methods/#operation/getExhibitorInfo) | `zoom_events:read:exhibitor`, `zoom_events:read:exhibitor:admin` |

### Files

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Initiate and complete the multipart file upload](/docs/api/rest/reference/event/methods/#operation/initiateAndCompleteAEventMultipartUpload.) | `zoom_events:write:file_upload`, `zoom_events:write:file_upload:admin` |
| [Upload events multipart files](/docs/api/rest/reference/event/methods/#operation/uploadMultipartEventFile) | `zoom_events:write:file_upload`, `zoom_events:write:file_upload:admin` |
| [Upload events file](/docs/api/rest/reference/event/methods/#operation/uploadEventFile) | `zoom_events:write:file_upload`, `zoom_events:write:file_upload:admin` |

### Hubs

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Creates a new hub host](/docs/api/rest/reference/event/methods/#operation/createHubHost) | `zoom_events:write:hub_host`, `zoom_events:write:hub_host:admin` |
| [List hub Hosts](/docs/api/rest/reference/event/methods/#operation/gethubhostList) | `zoom_events:read:list_hub_hosts`, `zoom_events:read:list_hub_hosts:admin` |
| [List hub videos](/docs/api/rest/reference/event/methods/#operation/ListHubVideos) | `zoom_events:read:list_hub_videos`, `zoom_events:read:list_hub_videos:admin` |
| [Remove hub host](/docs/api/rest/reference/event/methods/#operation/deleteHubHost) | `zoom_events:delete:hub_host`, `zoom_events:delete:hub_host:admin` |
| [List hubs](/docs/api/rest/reference/event/methods/#operation/getHubList) | `zoom_events:read:list_hubs`, `zoom_events:read:list_hubs:admin` |

### Registrants

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List registrants](/docs/api/rest/reference/event/methods/#operation/getRegistrants) | `zoom_events:read:list_registrants`, `zoom_events:read:list_registrants:admin` |
| [List session attendees](/docs/api/rest/reference/event/methods/#operation/getSessionAttendeeList) | `zoom_events:read:list_session_attendees`, `zoom_events:read:list_session_attendees:admin` |

### Reports

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get VOD channel registration report](/docs/api/rest/reference/event/methods/#operation/VodChannelReigistration) | `zoom_events:read:vod_registrations`, `zoom_events:read:vod_registrations:admin` |
| [Get event survey report](/docs/api/rest/reference/event/methods/#operation/EventSurveyReportApi) | `zoom_events:read:list_session_surveys`, `zoom_events:read:list_session_surveys:admin` |
| [Get session attendance report](/docs/api/rest/reference/event/methods/#operation/SessionAttendanceReport) | `zoom_events:read:session_attendance`, `zoom_events:read:session_attendance:admin` |
| [Get chat transcripts report](/docs/api/rest/reference/event/methods/#operation/ChatTranscriptsReport) | `zoom_events:read:chat_transcripts`, `zoom_events:read:chat_transcripts:admin` |
| [Get custom report](/docs/api/rest/reference/event/methods/#operation/getCustomEventReport) | `zoom_events:read:custom_report`, `zoom_events:read:custom_report:admin` |
| [Get event registrations report](/docs/api/rest/reference/event/methods/#operation/EventRegistrationsReport) | `zoom_events:read:event_registration`, `zoom_events:read:event_registration:admin` |
| [Get event attendance (Live or Lobby) report](/docs/api/rest/reference/event/methods/#operation/EventAttendanceReport) | `zoom_events:read:event_attendance`, `zoom_events:read:event_attendance:admin` |

### Sessions

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List sessions](/docs/api/rest/reference/event/methods/#operation/getEventSessionList) | `zoom_events:read:list_sessions`, `zoom_events:read:list_sessions:admin` |
| [List session reservations](/docs/api/rest/reference/event/methods/#operation/ListSessionReservations) | `zoom_events:read:list_session_reservations`, `zoom_events:read:list_session_reservations:admin` |
| [Add session reservations](/docs/api/rest/reference/event/methods/#operation/AddSessionReservations) | `zoom_events:write:session_reservations`, `zoom_events:write:session_reservations:admin` |
| [Update a session](/docs/api/rest/reference/event/methods/#operation/updateEventSession) | `zoom_events:update:session`, `zoom_events:update:session:admin` |
| [Get the session information](/docs/api/rest/reference/event/methods/#operation/getEventSessionInfo) | `zoom_events:read:session`, `zoom_events:read:session:admin` |
| [Create a session](/docs/api/rest/reference/event/methods/#operation/createEventSession) | `zoom_events:write:session`, `zoom_events:write:session:admin` |
| [List session polls](/docs/api/rest/reference/event/methods/#operation/getSessionPolls) | `zoom_events:read:list_session_polls`, `zoom_events:read:list_session_polls:admin` |
| [Get session livestream configuration](/docs/api/rest/reference/event/methods/#operation/getSessionLivestreamConfiguration) | `zoom_events:read:session_livestream_config`, `zoom_events:read:session_livestream_config:admin` |
| [Delete session reservations](/docs/api/rest/reference/event/methods/#operation/DeleteSessionReservations) | `zoom_events:delete:session_reservations`, `zoom_events:delete:session_reservations:admin` |
| [Update session livestream configuration](/docs/api/rest/reference/event/methods/#operation/UpdateSessionLivestreamConfiguration) | `zoom_events:update:session_livestream_config`, `zoom_events:update:session_livestream_config:admin` |
| [List session interpreters](/docs/api/rest/reference/event/methods/#operation/getSessionInterpreterList) | `zoom_events:read:list_session_interpreters`, `zoom_events:read:list_session_interpreters:admin` |
| [Delete a session](/docs/api/rest/reference/event/methods/#operation/deleteEventSession) | `zoom_events:delete:session`, `zoom_events:delete:session:admin` |
| [Create or update session polls](/docs/api/rest/reference/event/methods/#operation/updateSessionPolls) | `zoom_events:update:session_poll`, `zoom_events:update:session_poll:admin` |
| [Get ticket session join token by Event ID and Session ID](/docs/api/rest/reference/event/methods/#operation/getSessionJoinToken) | `zoom_events:read:session_token`, `zoom_events:read:session_token:admin` |
| [Create or update session interpreters](/docs/api/rest/reference/event/methods/#operation/updateSessionInterpreters) | `zoom_events:update:session_interpreter`, `zoom_events:update:session_interpreter:admin` |

### Speakers

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List speakers](/docs/api/rest/reference/event/methods/#operation/getSpeakers) | `zoom_events:read:list_speakers`, `zoom_events:read:list_speakers:admin` |
| [Get a speaker](/docs/api/rest/reference/event/methods/#operation/getSpeaker) | `zoom_events:read:speaker`, `zoom_events:read:speaker:admin` |
| [Create a speaker](/docs/api/rest/reference/event/methods/#operation/createSpeaker) | `zoom_events:write:speaker`, `zoom_events:write:speaker:admin` |
| [Delete a speaker](/docs/api/rest/reference/event/methods/#operation/deleteSpeaker) | `zoom_events:delete:speaker`, `zoom_events:delete:speaker:admin` |
| [Update a speaker](/docs/api/rest/reference/event/methods/#operation/updateSpeaker) | `zoom_events:update:speaker`, `zoom_events:update:speaker:admin` |

### Ticket Types

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List ticket types](/docs/api/rest/reference/event/methods/#operation/getEventTicketTypes) | `zoom_events:read:list_ticket_types`, `zoom_events:read:list_ticket_types:admin` |
| [Update registration questions for ticket type](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForTicketType) | `zoom_events:update:registraion_question`, `zoom_events:update:registraion_question:admin` |
| [Delete a ticket type](/docs/api/rest/reference/event/methods/#operation/deleteEventTicketType) | `zoom_events:delete:ticket_type`, `zoom_events:delete:ticket_type:admin` |
| [Update ticket type for an event](/docs/api/rest/reference/event/methods/#operation/updateTicketType) | `zoom_events:update:ticket_type`, `zoom_events:update:ticket_type:admin` |
| [List registration questions for ticket type](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForTicketType) | `zoom_events:read:list_registration_questions`, `zoom_events:read:list_registration_questions:admin` |
| [Create an event ticket type](/docs/api/rest/reference/event/methods/#operation/createTicketType) | `zoom_events:write:ticket_type`, `zoom_events:write:ticket_type:admin` |
| [Update registration questions for an event](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForEvent) | `zoom_events:update:registraion_question`, `zoom_events:update:registraion_question:admin` |
| [List registration questions for an event](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForEvent) | `zoom_events:read:list_registration_questions`, `zoom_events:read:list_registration_questions:admin` |

### Tickets

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update ticket](/docs/api/rest/reference/event/methods/#operation/Updateticket) | `zoom_events:write:ticket`, `zoom_events:write:ticket:admin` |
| [Create tickets](/docs/api/rest/reference/event/methods/#operation/createTickets) | `zoom_events:write:ticket`, `zoom_events:write:ticket:admin` |
| [Get a ticket](/docs/api/rest/reference/event/methods/#operation/getTicketDetails) | `zoom_events:read:ticket`, `zoom_events:read:ticket:admin` |
| [Delete a ticket](/docs/api/rest/reference/event/methods/#operation/deleteTicket) | `zoom_events:delete:ticket`, `zoom_events:delete:ticket:admin` |
| [List tickets](/docs/api/rest/reference/event/methods/#operation/getTickets) | `zoom_events:read:list_tickets`, `zoom_events:read:list_tickets:admin` |

### Video On-Demand

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [VOD channel actions](/docs/api/rest/reference/event/methods/#operation/vodChannelActions) | `zoom_events:update:vod_channel`, `zoom_events:update:vod_channel:admin` |
| [List VOD channel videos](/docs/api/rest/reference/event/methods/#operation/ListVODChannelVideos) | `zoom_events:read:list_vod_channel_videos`, `zoom_events:read:list_vod_channel_videos:admin` |
| [Delete VOD Channel](/docs/api/rest/reference/event/methods/#operation/DeleteVODChannel) | `zoom_events:delete:vod_channel`, `zoom_events:delete:vod_channel:admin` |
| [Create VOD channel](/docs/api/rest/reference/event/methods/#operation/createVodChannel) | `zoom_events:write:vod_channel`, `zoom_events:write:vod_channel:admin` |
| [Delete VOD channel video](/docs/api/rest/reference/event/methods/#operation/DeleteVODChannelVideo) | `zoom_events:delete:vod_channel_videos`, `zoom_events:delete:vod_channel_videos:admin` |
| [Update VOD channel](/docs/api/rest/reference/event/methods/#operation/UpdateVideoChannel) | `zoom_events:update:vod_channel`, `zoom_events:update:vod_channel:admin` |
| [Get VOD channel details](/docs/api/rest/reference/event/methods/#operation/getVODChannelDetail) | `zoom_events:read:vod_channel`, `zoom_events:read:vod_channel:admin` |
| [List channels](/docs/api/rest/reference/event/methods/#operation/getVODChannels) | `zoom_events:read:list_all_vod_channels`, `zoom_events:read:list_all_vod_channels:admin` |
| [Add VOD channel videos](/docs/api/rest/reference/event/methods/#operation/AddVODChannelVideos) | `zoom_events:write:vod_channel_videos`, `zoom_events:write:vod_channel_videos:admin` |

### Video On-Demand Registrations

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List VOD Registration](/docs/api/rest/reference/event/methods/#operation/ListVODRegistration) | `zoom_events:read:vod_registrations`, `zoom_events:read:vod_registrations:admin` |
| [Get VOD Registration Questions](/docs/api/rest/reference/event/methods/#operation/getRegistrationQuestionsForVODChannel) | `zoom_events:read:vod_registration_questions`, `zoom_events:read:vod_registration_questions:admin` |
| [update VOD channel registration questions](/docs/api/rest/reference/event/methods/#operation/updateRegistrationQuestionsForVODchannel) | `zoom_events:update:vod_registration_questions`, `zoom_events:update:vod_registration_questions:admin` |
| [VOD channel registration](/docs/api/rest/reference/event/methods/#operation/VODTicketRegistration) | `zoom_events:write:vod_registration`, `zoom_events:write:vod_registration:admin` |
