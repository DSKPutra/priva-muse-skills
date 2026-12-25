# Classic OAuth Scopes

Zoom classic scopes, captured from https://developers.zoom.us/docs/integrations/oauth-scopes/ . This page is the index: 436 scopes in 57 categories. Each scope's description and full associated-API list is in the detail file named above its category below. Confirm against the source before relying on a scope, since Zoom adds and retires scopes.

## How classic scope names work

The usual form is `{resource}:{action}` or `{resource}:{action}:{level}` — for example `meeting:read`, `meeting:write:admin`, `user:master`.

- No level (`meeting:read`) — generally the authorising user's own data.
- `:admin` (`meeting:write:admin`) — account-wide, all users; 243 of the 436 scopes end in `:admin`.
- `:master` (`user:master`, or `:read:master` / `:write:master`) — sub-accounts under a master account; 40 scopes carry it, and their associated APIs are usually the `/ma/` (master-account) variants.
- Actions are mostly `read` (218 scopes) and `write` (174); a few use `delete`, `update`, or a product-specific action such as `chat_channel:read:member`, `meeting:write:sip_dialing`, or `zva:read:km_kbs`.
- A write scope does not by itself list the read APIs for the same resource (`meeting:write` has no "Get a meeting"), so request read and write separately when you need both. The admin variant usually lists the same APIs as the user variant — the difference is whose data — but some add endpoints (`chat_channel:read:admin` adds channel activity logs and retention policy), so check the detail file.
- Two scopes have no colon at all: `scim2` and `user_profile`.

Classic scopes are broad: one scope unlocks every API listed under it. Granular scopes (`service:action:data_claim:access`) split the same access more narrowly; see `granular-scopes.md` here and `../concepts/scopes-architecture.md`. Both kinds can be requested in the same app.

## Caveats in the captured data

- 15 scopes list no associated APIs at the source: `clinical_note:read:admin`, `clinical_note:update:admin`, the four `number_management_numbers:*` scopes, `qm_evaluations:read`, `qm_evaluations:read:admin`, `qm_interactions:read`, `qm_interactions:read:admin`, `qm_interactions:write`, `qm_interactions:write:admin`, `aic_archive:read:admin`, `dialer:read:admin`, and `dialer:write:admin`.
- Some associated APIs are labelled `[Deprecated]` at the source, mainly under Zoom IQ and the account indicators settings; the non-deprecated equivalent is usually listed beside them.
- `division:wirte:admin` is spelled that way at the source — search for that exact string, not `division:write:admin`.
- Zoom Video Management API links were captured with malformed paths (`/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/...`); the operation names after `#operation/` are the usable part.
- Zoom's category names are not always tidy: `Contact Center`/`ContactCenter`, `Docs`/`Zoom Docs`, `Clips`/`Zoom Clips`, and `Meeting`/`Zoom Meeting` are separate categories with different scopes. Check both when a scope is not where you expect.

## Scopes by category

- `classic-scopes/account-calendar.md`
  - **Account** (3): `account:master`, `account:read:admin`, `account:write:admin`
  - **Billing** (1): `billing:master`
  - **Calendar** (4): `calendar:read`, `calendar:read:admin`, `calendar:write`, `calendar:write:admin`
- `classic-scopes/chat.md`
  - **Chat** (25): `chat:read`, `chat:read:admin`, `chat:write`, `chat:write:admin`, `chat_channel:read`, `chat_channel:read:admin`, `chat_channel:read:member`, `chat_channel:write`, `chat_channel:write:admin`, `chat_contact:read`, `chat_contact:write`, `chat_contact:write:admin`, `chat_event:write`, `chat_event:write:admin`, `chat_history_legal_hold:read:admin`, `chat_history_legal_hold:write:admin`, `chat_message:read`, `chat_message:read:admin`, `chat_message:write`, `chat_message:write:admin`, `chat_migration:read:admin`, `chat_migration:write:admin`, `imchat:bot`, `imchat:read:admin`, `imchat:write`
- `classic-scopes/clips-crc-contact-center.md`
  - **Clips** (4): `clips:read`, `clips:read:admin`, `clips:write`, `clips:write:admin`
  - **Conference Room Connector (CRC)** (11): `apiconnector:master`, `apiconnector:read:admin`, `apiconnector:write:admin`, `crc:master`, `crc:read:admin`, `crc_account:master`, `crc_account:read:admin`, `crc_account:write:admin`, `crc_rooms:master`, `crc_rooms:read:admin`, `crc_rooms:write:admin`
  - **Contact Center** (9): `contact_center_attachment:read:admin`, `contact_center_flow:write:admin`, `contact_center_messaging:read:admin`, `contact_center_messaging:write:admin`, `contact_center_routing_profile:write:admin`, `contact_center_team:read:admin`, `contact_center_team:write:admin`, `contact_center_user_template:read:admin`, `contact_center_user_template:write:admin`
- `classic-scopes/contact-center.md`
  - **ContactCenter** (49): `contact_center_asset_library:read:admin`, `contact_center_asset_library:write:admin`, `contact_center_contact:read:admin`, `contact_center_contact:write:admin`, `contact_center_disposition:read:admin`, `contact_center_disposition:write:admin`, `contact_center_engagement:read:admin`, `contact_center_engagement:write:admin`, `contact_center_flow:read:admin`, `contact_center_inbox:read:admin`, `contact_center_inbox:write:admin`, `contact_center_note:read:admin`, `contact_center_note:write`, `contact_center_operating_hours:read:admin`, `contact_center_operating_hours:write:admin`, `contact_center_operation_logs:read:admin`, `contact_center_outbound_campaign:delete:admin`, `contact_center_outbound_campaign:read:admin`, `contact_center_outbound_campaign:update:admin`, `contact_center_outbound_campaign:write:admin`, `contact_center_outbound_campaign_contactlist:read:admin`, `contact_center_outbound_campaign_contactlist:write:admin`, `contact_center_outbound_campaign_contacts:read:admin`, `contact_center_outbound_campaign_contacts:write:admin`, `contact_center_preference:read:admin`, `contact_center_preference:write:admin`, `contact_center_queue:read:admin`, `contact_center_queue:write:admin`, `contact_center_recording:read`, `contact_center_recording:read:admin`, `contact_center_recording:write:admin`, `contact_center_region:read:admin`, `contact_center_region:write:admin`, `contact_center_report:read:admin`, `contact_center_role:read:admin`, `contact_center_role:write:admin`, `contact_center_routing_profile:read:admin`, `contact_center_skill:read:admin`, `contact_center_skill:write:admin`, `contact_center_sms:master`, `contact_center_sms:read:admin`, `contact_center_user:read:admin`, `contact_center_user:write:admin`, `contact_center_variable:read:admin`, `contact_center_variable:write:admin`, `contact_center_variable_log:read:admin`, `contact_center_variable_log:write:admin`, `contact_center_voice_call:master`, `contact_center_voice_call:read:admin`
- `classic-scopes/contacts-docs-groups.md`
  - **Contacts** (2): `contact:read`, `contact:read:admin`
  - **Dashboard** (8): `dashboard:master`, `dashboard:read:admin`, `dashboard_crc:read:admin`, `dashboard_home:read:admin`, `dashboard_im:read:admin`, `dashboard_meetings:read:admin`, `dashboard_webinars:read:admin`, `dashboard_zr:read:admin`
  - **Device** (2): `device:read:admin`, `device:write:admin`
  - **Devices (H323)** (3): `h323:master`, `h323:read:admin`, `h323:write:admin`
  - **Docs** (10): `docs:delete`, `docs:delete:admin`, `docs:read:admin`, `docs:write:admin`, `docs_file_uploads:write`, `docs_file_uploads:write:admin`, `docs_import:read`, `docs_import:read:admin`, `docs_import:write`, `docs_import:write:admin`
  - **Group** (3): `group:master`, `group:read:admin`, `group:write:admin`
  - **IM Group** (5): `contact_group:read:admin`, `contact_group:write:admin`, `imgroup:master`, `imgroup:read:admin`, `imgroup:write:admin`
  - **Integration Healthcare** (2): `clinical_note:read:admin`, `clinical_note:update:admin`
- `classic-scopes/mail-marketplace-meeting.md`
  - **Mail** (4): `mail:read`, `mail:read:admin`, `mail:write`, `mail:write:admin`
  - **Marketplace** (9): `marketplace_app:master`, `marketplace_app:read`, `marketplace_app:read:admin`, `marketplace_app:write`, `marketplace_app:write:admin`, `marketplace_custom_fields:read`, `marketplace_custom_fields:read:admin`, `marketplace_entitlement:read`, `marketplace_entitlement:read:admin`
  - **Meeting** (19): `information_barriers:read:admin`, `information_barriers:read:master`, `information_barriers:write:admin`, `information_barriers:write:master`, `meeting:master`, `meeting:read`, `meeting:read:admin`, `meeting:write`, `meeting:write:admin`, `meeting:write:admin:sip_dialing`, `meeting:write:sip_dialing`, `meeting_summary:master`, `meeting_summary:read`, `meeting_summary:read:admin`, `meeting_token:read:admin:live_streaming`, `meeting_token:read:admin:local_archiving`, `meeting_token:read:admin:local_recording`, `meeting_token:read:live_streaming`, `meeting_token:read:local_recording`
  - **NumberManagement** (4): `number_management_numbers:read:admin`, `number_management_numbers:read:master`, `number_management_numbers:write:admin`, `number_management_numbers:write:master`
  - **PAC** (3): `pac:master`, `pac:read`, `pac:read:admin`
- `classic-scopes/phone-master.md`
  - **Phone** (1): `phone:master`
- `classic-scopes/phone-read-write.md`
  - **Phone** (3): `phone:read`, `phone:read:admin`, `phone:write`
- `classic-scopes/phone-write-admin.md`
  - **Phone** (24): `phone:write:admin`, `phone_call_log:master`, `phone_call_log:read`, `phone_call_log:read:admin`, `phone_call_log:write`, `phone_call_log:write:admin`, `phone_peering:master`, `phone_peering:read:admin`, `phone_peering:write:admin`, `phone_recording:master`, `phone_recording:read`, `phone_recording:read:admin`, `phone_recording:write`, `phone_recording:write:admin`, `phone_sms:master`, `phone_sms:read`, `phone_sms:read:admin`, `phone_sms:write`, `phone_sms:write:admin`, `phone_voicemail:master`, `phone_voicemail:read`, `phone_voicemail:read:admin`, `phone_voicemail:write`, `phone_voicemail:write:admin`
- `classic-scopes/quality-recording-report-role.md`
  - **QualityManagement** (4): `qm_evaluations:read`, `qm_evaluations:read:admin`, `qm_interactions:read`, `qm_interactions:read:admin`
  - **Recording** (5): `recording:master`, `recording:read`, `recording:read:admin`, `recording:write`, `recording:write:admin`
  - **Report** (4): `report:master`, `report:read:admin`, `report_chat:read:admin`, `zva_report:read:admin`
  - **Role** (3): `role:master`, `role:read:admin`, `role:write:admin`
- `classic-scopes/room-scheduler.md`
  - **Room** (3): `room:master`, `room:read:admin`, `room:write:admin`
  - **Rooms Web** (2): `room:read:master`, `room:write:master`
  - **SCIM2** (1): `scim2`
  - **SIP** (4): `sip_phone:master`, `sip_phone:read:admin`, `sip_phone:write:admin`, `sip_trunk:master`
  - **SMS** (1): `contact_center_sms:write:admin`
  - **Scheduler** (4): `scheduler:read`, `scheduler:read:admin`, `scheduler:write`, `scheduler:write:admin`
  - **Special** (2): `app:deeplink:write`, `app:deeplink:write:admin`
  - **Special&ChatBot** (2): `app:notification:read`, `app:notification:write`
  - **Survey Management** (2): `survey:master`, `survey:read:admin`
  - **TSP** (5): `tsp:master`, `tsp:read`, `tsp:read:admin`, `tsp:write`, `tsp:write:admin`
- `classic-scopes/tasks-user-visitor.md`
  - **Tasks** (18): `tasks:delete`, `tasks:delete:admin`, `tasks:read`, `tasks:read:admin`, `tasks:write`, `tasks:write:admin`, `tasks_assignee:read`, `tasks_assignee:read:admin`, `tasks_assignee:write`, `tasks_assignee:write:admin`, `tasks_collaborator:read`, `tasks_collaborator:read:admin`, `tasks_collaborator:write`, `tasks_collaborator:write:admin`, `tasks_comment:read`, `tasks_comment:read:admin`, `tasks_comment:write`, `tasks_comment:write:admin`
  - **TrackingField** (3): `tracking_fields:master`, `tracking_fields:read:admin`, `tracking_fields:write:admin`
  - **User** (8): `user:master`, `user:read`, `user:read:admin`, `user:write`, `user:write:admin`, `user_info:read`, `user_profile`, `user_zak:read`
  - **Visitor Management** (3): `visitor_management:read`, `visitor_management:write`, `visitor_management:write:admin`
- `classic-scopes/webinar-whiteboard-workspace.md`
  - **Webinar** (12): `webinar:master`, `webinar:read`, `webinar:read:admin`, `webinar:write`, `webinar:write:admin`, `webinar:write:admin:sip_dialing`, `webinar:write:sip_dialing`, `webinar_token:read:admin:live_streaming`, `webinar_token:read:admin:local_archiving`, `webinar_token:read:admin:local_recording`, `webinar_token:read:live_streaming`, `webinar_token:read:local_recording`
  - **Whiteboard** (28): `whiteboard:read`, `whiteboard:read:admin`, `whiteboard:write`, `whiteboard:write:admin`, `whiteboard_collaborator:read:admin`, `whiteboard_collaborator:write:admin`, `whiteboard_content:read`, `whiteboard_content:read:admin`, `whiteboard_export:write`, `whiteboard_export:write:admin`, `whiteboard_file:read`, `whiteboard_file:read:admin`, `whiteboard_file:write`, `whiteboard_file:write:admin`, `whiteboard_import:read`, `whiteboard_import:read:admin`, `whiteboard_import:write`, `whiteboard_import:write:admin`, `whiteboard_project:read`, `whiteboard_project:read:admin`, `whiteboard_project:write`, `whiteboard_project:write:admin`, `whiteboard_project_collaborator:read`, `whiteboard_project_collaborator:read:admin`, `whiteboard_project_collaborator:write`, `whiteboard_project_collaborator:write:admin`, `whiteboard_share_setting:write`, `whiteboard_share_setting:write:admin`
  - **Workspace** (4): `workspace:read`, `workspace:read:admin`, `workspace:write`, `workspace:write:admin`
- `classic-scopes/zoom-events.md`
  - **Zoom AIC** (1): `aic_archive:read:admin`
  - **Zoom Account** (2): `data_request:read:admin`, `data_request:write:admin`
  - **Zoom Auto Dialer** (2): `dialer:read:admin`, `dialer:write:admin`
  - **Zoom Clips** (1): `clips:read:master`
  - **Zoom Docs** (2): `docs:read`, `docs:write`
  - **Zoom Events** (58): `zoom_events_access_links:read`, `zoom_events_access_links:read:admin`, `zoom_events_access_links:write`, `zoom_events_access_links:write:admin`, `zoom_events_attendee_actions:read`, `zoom_events_attendee_actions:read:admin`, `zoom_events_attendee_actions:write`, `zoom_events_attendee_actions:write:admin`, `zoom_events_basic:read`, `zoom_events_basic:read:admin`, `zoom_events_basic:write`, `zoom_events_basic:write:admin`, `zoom_events_coeditor:write`, `zoom_events_coeditor:write:admin`, `zoom_events_coeditors:read`, `zoom_events_coeditors:read:admin`, `zoom_events_email:read`, `zoom_events_email:read:admin`, `zoom_events_exhibitors:read`, `zoom_events_exhibitors:read:admin`, `zoom_events_exhibitors:write`, `zoom_events_exhibitors:write:admin`, `zoom_events_file:write`, `zoom_events_file:write:admin`, `zoom_events_hub:write`, `zoom_events_hub:write:admin`, `zoom_events_hubs:read`, `zoom_events_hubs:read:admin`, `zoom_events_registrants:read`, `zoom_events_registrants:read:admin`, `zoom_events_reports:read`, `zoom_events_reports:read:admin`, `zoom_events_sessions:read`, `zoom_events_sessions:read:admin`, `zoom_events_sessions:write`, `zoom_events_sessions:write:admin`, `zoom_events_speakers:read`, `zoom_events_speakers:read:admin`, `zoom_events_speakers:write`, `zoom_events_speakers:write:admin`, `zoom_events_ticket_types:read`, `zoom_events_ticket_types:read:admin`, `zoom_events_ticket_types:write`, `zoom_events_ticket_types:write:admin`, `zoom_events_tickets:read`, `zoom_events_tickets:read:admin`, `zoom_events_tickets:write`, `zoom_events_tickets:write:admin`, `zoom_events_vod_channels:read`, `zoom_events_vod_channels:read:admin`, `zoom_events_vod_channels:write`, `zoom_events_vod_channels:write:admin`, `zoom_events_vod_registration:read`, `zoom_events_vod_registration:read:admin`, `zoom_events_vod_registration:write`, `zoom_events_vod_registration:write:admin`, `zoom_events_vod_reports:read`, `zoom_events_vod_reports:read:admin`
- `classic-scopes/zoom-iq-video-commerce.md`
  - **Zoom IQ** (20): `iq_account:read:admin`, `iq_coaching:read`, `iq_coaching:read:admin`, `iq_comment:read`, `iq_comment:read:admin`, `iq_comment:write`, `iq_comment:write:admin`, `iq_conversation:read`, `iq_conversation:read:admin`, `iq_conversation:write`, `iq_conversation:write:admin`, `iq_deal:read`, `iq_deal:read:admin`, `iq_deal:write`, `iq_deal:write:admin`, `iq_playlist:read`, `iq_playlist:read:admin`, `iq_team:read`, `iq_team:read:admin`, `iq_team:write:admin`
  - **Zoom Meeting** (2): `meeting_summary:write`, `meeting_summary:write:admin`
  - **Zoom Quality Management** (2): `qm_interactions:write`, `qm_interactions:write:admin`
  - **Zoom User** (2): `division:read:admin`, `division:wirte:admin`
  - **Zoom Video Management** (12): `video_mgmt_channels:read`, `video_mgmt_channels:read:admin`, `video_mgmt_channels:write`, `video_mgmt_channels:write:admin`, `video_mgmt_file:write`, `video_mgmt_file:write:admin`, `video_mgmt_playlists:read`, `video_mgmt_playlists:read:admin`, `video_mgmt_playlists:write`, `video_mgmt_playlists:write:admin`, `video_mgmt_videos:read`, `video_mgmt_videos:read:admin`
  - **ZoomCommerce** (2): `zoom_commerce:read:admin`, `zoom_commerce:write:admin`
  - **ZoomVirtualAgent** (3): `zva:read:km_kbs`, `zva:write:km_kbs`, `zva_report:read`
  - **workforce_management** (1): `workforce_management:read:admin`

## Detail Files

Each file holds every scope's full description and associated-API list for its categories. Open one with `muse.read` when you need the exact APIs a scope unlocks.

- `~/workspace/custom-skills/oauth/references/classic-scopes/account-calendar.md` — Account, Billing, Calendar.
- `~/workspace/custom-skills/oauth/references/classic-scopes/chat.md` — Chat, including chat channels, messages, contacts, legal hold, migration, and chatbot scopes.
- `~/workspace/custom-skills/oauth/references/classic-scopes/clips-crc-contact-center.md` — Clips, Conference Room Connector (CRC), Contact Center.
- `~/workspace/custom-skills/oauth/references/classic-scopes/contact-center.md` — ContactCenter: queues, engagements, flows, inboxes, recordings, reports, roles, skills, users, variables.
- `~/workspace/custom-skills/oauth/references/classic-scopes/contacts-docs-groups.md` — Contacts, Dashboard, Device, Devices (H323), Docs, Group, IM Group, Integration Healthcare.
- `~/workspace/custom-skills/oauth/references/classic-scopes/mail-marketplace-meeting.md` — Mail, Marketplace, Meeting (including meeting summaries and tokens), NumberManagement, PAC.
- `~/workspace/custom-skills/oauth/references/classic-scopes/phone-master.md` — `phone:master` alone; its associated-API list is the longest in the reference.
- `~/workspace/custom-skills/oauth/references/classic-scopes/phone-read-write.md` — `phone:read`, `phone:read:admin`, `phone:write`.
- `~/workspace/custom-skills/oauth/references/classic-scopes/phone-write-admin.md` — `phone:write:admin` plus the `phone_call_log:*`, `phone_peering:*`, `phone_recording:*`, `phone_sms:*`, and `phone_voicemail:*` scopes.
- `~/workspace/custom-skills/oauth/references/classic-scopes/quality-recording-report-role.md` — QualityManagement, Recording, Report, Role.
- `~/workspace/custom-skills/oauth/references/classic-scopes/room-scheduler.md` — Room, Rooms Web, SCIM2, SIP, SMS, Scheduler, Special, Special&ChatBot, Survey Management, TSP.
- `~/workspace/custom-skills/oauth/references/classic-scopes/tasks-user-visitor.md` — Tasks, TrackingField, User, Visitor Management.
- `~/workspace/custom-skills/oauth/references/classic-scopes/webinar-whiteboard-workspace.md` — Webinar, Whiteboard, Workspace.
- `~/workspace/custom-skills/oauth/references/classic-scopes/zoom-events.md` — Zoom AIC, Zoom Account, Zoom Auto Dialer, Zoom Clips, Zoom Docs, Zoom Events.
- `~/workspace/custom-skills/oauth/references/classic-scopes/zoom-iq-video-commerce.md` — Zoom IQ, Zoom Meeting, Zoom Quality Management, Zoom User, Zoom Video Management, ZoomCommerce, ZoomVirtualAgent, workforce_management.

