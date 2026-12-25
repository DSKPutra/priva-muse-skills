# Granular OAuth Scopes

Zoom granular scopes, captured from https://developers.zoom.us/docs/integrations/oauth-scopes-granular/ . This page is the index: 2,274 endpoint rows across 25 product areas, naming 2,501 unique scopes. Each row — API endpoint and the scope(s) Zoom associates with it — is in the detail file for its product area below. Confirm against the source before relying on a scope, since Zoom adds and retires scopes.

## How granular scope names work

The usual form is `{service}:{action}:{data_claim}` with an optional access suffix — for example `meeting:write:meeting`, `meeting:write:meeting:admin`, `meeting:write:meeting:master`.

- No suffix (566 of the 2,501 scopes) — the authorising user's own data; these usually appear in a row beside their `:admin` counterpart.
- `:admin` (1,300 scopes) — account-wide, all users.
- `:master` (635 scopes) — sub-accounts under a master account; their rows are usually the `/ma/` (master-account) variant of the endpoint, listed as a separate row from the `/methods/` variant. Of the 2,274 rows, 1,566 link to `/methods/`, 707 to `/ma/`, and 1 (Zoom Auto Dialer) links elsewhere — see caveats.
- Actions are `read` (1,117 scopes), `write` (508), `update` (439), `delete` (432), and `patch` (3: `contact_center:patch:queue_operating_hours:admin`, `phone:patch:alert_setting:admin`, `phone:patch:alert_setting:master`); the remaining two scopes are the anomalies in the caveats below. Read, write, update, and delete are separate scopes — `meeting:write:meeting` does not cover getting or deleting a meeting — so request each action you need.
- The service prefix does not always match the product area: Zoom Meeting rows use `meeting:`, `webinar:`, `cloud_recording:`, `archiving:`, `report:`, `device:`, `h323_device:`, `pac:`, `sip_connected_audio:`, `sip_phone:`, `tsp:`, and `tracking_field:`; Zoom Mail uses `email:`; Zoom Account dashboards use `dashboard:`; Team Chat contacts use `contact:` and `contact_group:`; Zoom Rooms workspaces and visitors use `workspace:` and `visitor_management:`; Zoom Revenue Accelerator uses `zra:` and Zoom Virtual Agent `zva:`. Search the detail files by scope prefix as well as by product name.
- Granular scopes split access more narrowly than classic scopes (`classic-scopes.md` here, format and trade-offs in `../concepts/scopes-architecture.md`). Both kinds can be requested in the same app.

## Common lookups

| Task | Scope(s) |
|------|----------|
| Create a meeting | `meeting:write:meeting`, `meeting:write:meeting:admin` (`:master` for the `/ma/` variant) |
| Get / list meetings | `meeting:read:meeting`, `meeting:read:list_meetings` (each also `:admin`, `:master`) |
| Get meeting recordings | `cloud_recording:read:list_recording_files` (also `:admin`, `:master`) |
| List users | `user:read:list_users:admin` (`:master` for sub-accounts; no user-level variant) |
| Send a Team Chat message | `team_chat:write:user_message`, `team_chat:write:user_message:admin` |
| Create a Docs file | `docs:write:file`, `docs:write:file:admin` |
| Create a whiteboard | `whiteboard:write:whiteboard` (no `:admin` variant captured) |
| Create a Zoom Event | `zoom_events:write:event`, `zoom_events:write:event:admin` |
| List Zoom Phone call logs | `phone:read:list_call_logs` (also `:admin`, `:master`) |

## Caveats in the captured data

These are reproduced exactly as captured; search for the exact string, and verify against the source before using one:

- Misspelled scope names: `contact_center:udpate:region:admin` (not `update`), `contact_center:read:clousre_hour_flow:admin`, `contact_center:read:list_system_statues:admin`, `zoom_events:update:registraion_question` and its `:admin` variant, `zra:write:team_manages:admin` (beside correctly spelled `zra:read:team_managers:admin`).
- `contact_center:write:queue disposition:admin` contains a space where every other scope uses an underscore.
- `scim2:admin` is the only scope with no action or data claim; it covers all 11 SCIM group and user rows.
- Some scopes look mismatched to their endpoint — for example assigning and listing Contact Center queue supervisors both name `contact_center:delete:queue_supervisor:admin`, posting a Zoom Phone SMS names `phone:read:sms_message`, and adding a Revenue Accelerator conversation comment names `zra:read:list_conversation_comments`. Treat the row as captured data to verify, not as a pattern to extrapolate.
- 21 rows are labelled `[Deprecated]`, mostly Zoom Revenue Accelerator conversations and deals; the non-deprecated equivalent is usually listed beside them with the same scopes.
- Zoom Video Management API links were captured with malformed paths (`/docs/api/rest/reference/https:/developers.zoom.us/docs/api/methods/#operation/...`); the operation names after `#operation/` are the usable part. Zoom Scheduler rows link under the `phone` reference path, and the single Zoom Auto Dialer row (`zoom_auto_dialer:update:prospects:admin`) links to the OAuth error-messages page instead of an API reference.

## Detail Files

Each file holds every endpoint row and its scope(s) for its product areas, exactly as captured. Open one with `muse.read` when you need the scope for a specific endpoint.

- `~/workspace/custom-skills/oauth/references/granular-scopes/crc-docs-marketplace-tasks.md` — Conference Room Connector (CRC), Docs, Marketplace, QSS, SCIM, Tasks (97 rows): CRC account, API connectors, Cisco/Polycom rooms, room templates; Docs files, uploads, import; Marketplace apps and manifests; QSS dashboards; SCIM groups and users; task assignees, collaborators, comments.
- `~/workspace/custom-skills/oauth/references/granular-scopes/contact-center-address-books-operating-hours.md` — Contact Center, Address Books to Operating Hours (130 rows): address books, agent statuses, asset library, call control, campaigns, dispositions, engagements, flows, inboxes, logs, messaging, notes, operating hours.
- `~/workspace/custom-skills/oauth/references/granular-scopes/contact-center-queues-variables.md` — Contact Center, Queues to Variables (142 rows): queues, recordings, regions, CX Analytics and legacy reports, roles, routing profiles, SMS, skills, teams, users, variables.
- `~/workspace/custom-skills/oauth/references/granular-scopes/team-chat-whiteboard.md` — Team Chat and Whiteboard (144 rows): channels (user- and account-level), mention groups, messages, files, emoji, migration, legal hold, shared spaces, contacts and IM groups; whiteboard documents, collaborators, projects, export, import, archiving, settings.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-account-billing.md` — Zoom Account, Zoom Auto Dialer, Zoom Billing (136 rows): account and sub-account settings, dashboards and QoS, data requests, information barriers, roles, surveys; auto dialer prospects; billing plans and invoices.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-calendar-clips-commerce-mail.md` — Zoom Calendar, Zoom Clips, Zoom Commerce, Zoom Mail (113 rows): calendars, ACLs, events, freebusy; clips and collaborators; commerce accounts, orders, quotes, subscriptions, deal registration; mail drafts, messages, labels, threads, delegates, filters.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-events.md` — Zoom Events (88 rows): events, sessions, speakers, exhibitors, hubs, registrants, tickets and ticket types, access links, co-editors, reports, VOD channels and registrations.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-meeting-archiving-polls.md` — Zoom Meeting, Archiving to Polls (122 rows): archiving, cloud recording, devices and H.323 devices, in-meeting apps and features, invitation and registration, live streaming, meetings, PAC, polls.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-meeting-reports-webinars.md` — Zoom Meeting, Reports to Webinars (205 rows): reports, SIP connected audio and SIP phone, summaries, surveys, TSP, templates, tracking fields, webinars.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-phone-accounts-common-areas.md` — Zoom Phone, Accounts to Common Areas (183 rows): account settings, alerts, audio library, auto receptionists, billing accounts, blocked lists, call handling, call logs, call queues, carrier reseller, common areas.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-phone-dashboard-monitoring-groups.md` — Zoom Phone, Dashboard to Monitoring Groups (164 rows): location and QoS dashboard, device line keys, dial-by-name directory, emergency addresses and locations, external contacts, fax, firmware rules, group call pickup, groups, IVR, inbound blocked list, line keys, monitoring groups.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-phone-outbound-calling-recordings.md` — Zoom Phone, Outbound Calling to Recordings (156 rows): outbound calling rules, phone devices, numbers, plans, roles, private directory, provider exchange, provision templates, recordings.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-phone-reports-zoom-rooms.md` — Zoom Phone, Reports to Zoom Rooms (199 rows): reports, routing rules, SMS, SMS campaigns and consent, setting templates, settings, shared line appearance and groups, sites, users, voicemails, Zoom Rooms under Phone.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-rooms.md` — Zoom Rooms (170 rows): room apps, visitor management, workspaces and reservations, rooms and device profiles, account profile and settings, calendar services, digital signage and background content, devices, locations, tags.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-revenue-accelerator-scheduler-virtual-agent.md` — Zoom Revenue Accelerator, Zoom Scheduler, Zoom Virtual Agent (94 rows): ZRA accounts, conversations, deals, scheduled meetings, teams; scheduler routing forms, analytics, availability, scheduled events, schedules, links, shares; ZVA knowledge management and reports.
- `~/workspace/custom-skills/oauth/references/granular-scopes/zoom-user-video-management.md` — Zoom User and Zoom Video Management (131 rows): divisions, groups, users (settings, assistants, schedulers, ZAK, tokens); video channels, permissions, playlists, videos, files.
