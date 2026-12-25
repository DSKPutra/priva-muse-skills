# Zoom Phone API

Authoritative endpoint inventory for Zoom Phone. This document is the entry point; the endpoint rows live in the four detail files listed at the end, grouped alphabetically by tag.

## Canonical Source

- OpenAPI JSON: https://developers.zoom.us/api-hub/phone/methods/endpoints.json
- Base URL: `https://api.zoom.us/v2`
- Authentication details: [authentication.md](authentication.md)

## Notes

- Endpoint methods and paths in the detail files mirror the official Zoom API Hub `paths` object.
- Scope names are defined per operation and frequently use granular scope names. Check the API Hub operation page for the exact scopes before implementation; this inventory does not list scopes.
- Use this document and its detail files for endpoint discovery and inventory. Use `../examples/` for orchestration patterns, not as the canonical source of path names.
- Preserve path spellings exactly as listed. Notable irregularities: fax upload is `POST /fax/files`, outside `/phone`; the AI call summary and one SMS campaign route use singular `/phone/user/{userId}/...` where neighbouring routes use `/phone/users/{userId}/...`; Shared Line Group routes mix `{sharedLineGroupId}` and `{slgId}`; Dashboard call metrics use `{callId}` for QoS and `{call_id}` for call details.

## Coverage

| Metric | Value |
|--------|-------|
| Endpoint operations | 354 |
| Path templates | 213 |
| Tags | 47 |

## Tag Index

Tags are alphabetical, with operation counts. Open the detail file for the tag's range to get its method, endpoint, summary, and operation ID rows.

**Accounts to Common Areas (92 operations)** — [phone-endpoints-accounts-common-areas.md](phone-endpoints-accounts-common-areas.md)
Accounts 4 · Alerts 5 · Audio Library 6 · Auto Receptionists 13 · Billing Account 2 · Blocked List 5 · Call Handling 4 · Call Logs 15 · Call Queues 17 · Carrier Reseller 4 · Common Areas 17

**Dashboard to Monitoring Groups (84 operations)** — [phone-endpoints-dashboard-monitoring-groups.md](phone-endpoints-dashboard-monitoring-groups.md)
Dashboard 11 · Device Line Keys 2 · Dial by Name Directory 6 · Emergency Addresses 5 · Emergency Service Locations 6 · External Contacts 5 · Fax 8 · Firmware Update Rules 6 · Group Call Pickup 8 · Groups 3 · Inbound Blocked List 10 · IVR 2 · Line Keys 3 · Monitoring Groups 9

**Outbound Calling to Settings (99 operations)** — [phone-endpoints-outbound-calling-settings.md](phone-endpoints-outbound-calling-settings.md)
Outbound Calling 24 · Phone Devices 11 · Phone Numbers 8 · Phone Plans 2 · Phone Roles 11 · Private Directory 4 · Provider Exchange 5 · Provision Templates 5 · Recordings 8 · Reports 4 · Routing Rules 5 · Setting Templates 4 · Settings 8

**Shared Line Appearance to Zoom Rooms (79 operations)** — [phone-endpoints-shared-line-zoom-rooms.md](phone-endpoints-shared-line-zoom-rooms.md)
Shared Line Appearance 1 · Shared Line Group 16 · Sites 12 · SMS 7 · SMS Campaign 7 · SMS Consent 1 · Users 18 · Voicemails 7 · Zoom Rooms 10

## Detail Files

- `~/workspace/custom-skills/rest-api/references/phone-endpoints-accounts-common-areas.md` — 92 endpoint rows, Accounts to Common Areas. Open with `muse.read` when the task touches a tag in that range of the Tag Index above.
- `~/workspace/custom-skills/rest-api/references/phone-endpoints-dashboard-monitoring-groups.md` — 84 endpoint rows, Dashboard to Monitoring Groups. Open with `muse.read` when the task touches a tag in that range of the Tag Index above.
- `~/workspace/custom-skills/rest-api/references/phone-endpoints-outbound-calling-settings.md` — 99 endpoint rows, Outbound Calling to Settings. Open with `muse.read` when the task touches a tag in that range of the Tag Index above.
- `~/workspace/custom-skills/rest-api/references/phone-endpoints-shared-line-zoom-rooms.md` — 79 endpoint rows, Shared Line Appearance to Zoom Rooms. Open with `muse.read` when the task touches a tag in that range of the Tag Index above.
