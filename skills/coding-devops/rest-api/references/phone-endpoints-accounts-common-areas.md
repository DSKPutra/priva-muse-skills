# Zoom Phone API endpoints — Accounts to Common Areas

92 endpoint rows, grouped by tag in alphabetical order. For the canonical OpenAPI source, base URL, authentication, and scope guidance, see [phone.md](phone.md).

## Endpoints by Tag

### Accounts

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/account_settings` | List an account's Zoom Phone settings | `listZoomPhoneAccountSettings` |
| DELETE | `/phone/outbound_caller_id/customized_numbers` | Delete phone numbers for an account's customized outbound caller ID | `deleteOutboundCallerNumbers` |
| GET | `/phone/outbound_caller_id/customized_numbers` | List an account's customized outbound caller ID phone numbers | `listCustomizeOutboundCallerNumbers` |
| POST | `/phone/outbound_caller_id/customized_numbers` | Add phone numbers for an account's customized outbound caller ID | `addOutboundCallerNumbers` |

### Alerts

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/alert_settings` | List alert settings with paging query | `ListAlertSettingsWithPagingQuery` |
| POST | `/phone/alert_settings` | Add an alert setting | `AddAnAlertSetting` |
| DELETE | `/phone/alert_settings/{alertSettingId}` | Delete an alert setting | `DeleteAnAlertSetting` |
| GET | `/phone/alert_settings/{alertSettingId}` | Get alert setting details | `GetAlertSettingDetails` |
| PATCH | `/phone/alert_settings/{alertSettingId}` | Update an alert setting | `UpdateAnAlertSetting` |

### Audio Library

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| DELETE | `/phone/audios/{audioId}` | Delete an audio item | `DeleteAudioItem` |
| GET | `/phone/audios/{audioId}` | Get an audio item | `GetAudioItem` |
| PATCH | `/phone/audios/{audioId}` | Update an audio item | `UpdateAudioItem` |
| GET | `/phone/users/{userId}/audios` | List audio items | `ListAudioItems` |
| POST | `/phone/users/{userId}/audios` | Add an audio item for text-to-speech conversion | `AddAnAudio` |
| POST | `/phone/users/{userId}/audios/batch` | Add audio items | `AddAudioItem` |

### Auto Receptionists

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/auto_receptionists` | List auto receptionists | `listAutoReceptionists` |
| POST | `/phone/auto_receptionists` | Add an auto receptionist | `addAutoReceptionist` |
| DELETE | `/phone/auto_receptionists/{autoReceptionistId}` | Delete a non-primary auto receptionist | `deleteAutoReceptionist` |
| GET | `/phone/auto_receptionists/{autoReceptionistId}` | Get an auto receptionist | `getAutoReceptionistDetail` |
| PATCH | `/phone/auto_receptionists/{autoReceptionistId}` | Update an auto receptionist | `updateAutoReceptionist` |
| DELETE | `/phone/auto_receptionists/{autoReceptionistId}/phone_numbers` | Unassign all phone numbers | `unassignAllPhoneNumsAutoReceptionist` |
| POST | `/phone/auto_receptionists/{autoReceptionistId}/phone_numbers` | Assign phone numbers | `assignPhoneNumbersAutoReceptionist` |
| DELETE | `/phone/auto_receptionists/{autoReceptionistId}/phone_numbers/{phoneNumberId}` | Unassign a phone number | `unassignAPhoneNumAutoReceptionist` |
| GET | `/phone/auto_receptionists/{autoReceptionistId}/policies` | Get an auto receptionist policy | `getAutoReceptionistsPolicy` |
| PATCH | `/phone/auto_receptionists/{autoReceptionistId}/policies` | Update an auto receptionist policy | `updateAutoReceptionistPolicy` |
| DELETE | `/phone/auto_receptionists/{autoReceptionistId}/policies/{policyType}` | Delete a policy subsetting | `DeletePolicy` |
| PATCH | `/phone/auto_receptionists/{autoReceptionistId}/policies/{policyType}` | Update a policy subsetting | `updatePolicy` |
| POST | `/phone/auto_receptionists/{autoReceptionistId}/policies/{policyType}` | Add a policy subsetting | `AddPolicy` |

### Billing Account

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/billing_accounts` | List billing accounts | `listBillingAccount` |
| GET | `/phone/billing_accounts/{billingAccountId}` | Get billing account details | `GetABillingAccount` |

### Blocked List

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/blocked_list` | List blocked lists | `listBlockedList` |
| POST | `/phone/blocked_list` | Create a blocked list | `addAnumberToBlockedList` |
| DELETE | `/phone/blocked_list/{blockedListId}` | Delete a blocked list | `deleteABlockedList` |
| GET | `/phone/blocked_list/{blockedListId}` | Get blocked list details | `getABlockedList` |
| PATCH | `/phone/blocked_list/{blockedListId}` | Update a blocked list | `updateBlockedList` |

### Call Handling

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/extension/{extensionId}/call_handling/settings` | Get call handling settings | `getCallHandling` |
| DELETE | `/phone/extension/{extensionId}/call_handling/settings/{settingType}` | Delete a call handling setting | `deleteCallHandling` |
| PATCH | `/phone/extension/{extensionId}/call_handling/settings/{settingType}` | Update a call handling setting | `updateCallHandling` |
| POST | `/phone/extension/{extensionId}/call_handling/settings/{settingType}` | Add a call handling setting | `addCallHandling` |

### Call Logs

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/call_element/{callElementId}` | Get call element | `getCallElement` |
| GET | `/phone/call_history` | Get account's call history | `accountCallHistory` |
| GET | `/phone/call_history/{callHistoryUuid}` | Get call history | `getCallPath` |
| PATCH | `/phone/call_history/{callLogId}/client_code` | Add a client code to a call history | `addClientCodeToCallHistory` |
| GET | `/phone/call_history_detail/{callHistoryId}` | Get call history detail | `getCallHistoryDetail` |
| GET | `/phone/call_logs` | Get account's call logs | `accountCallLogs` |
| GET | `/phone/call_logs/{callLogId}` | Get call log details | `getCallLogDetails` |
| PUT | `/phone/call_logs/{callLogId}/client_code` | Add a client code to a call log | `addClientCodeToCallLog` |
| GET | `/phone/user/{userId}/ai_call_summary/{aiCallSummaryId}` | Get User AI Call Summary Detail | `getUserAICallSummary` |
| GET | `/phone/users/{userId}/call_history` | Get user's call history | `phoneUserCallHistory` |
| GET | `/phone/users/{userId}/call_history/sync` | Sync user's call history | `syncUserCallHistory` |
| DELETE | `/phone/users/{userId}/call_history/{callLogId}` | Delete a user's call history | `deleteUserCallHistory` |
| GET | `/phone/users/{userId}/call_logs` | Get user's call logs | `phoneUserCallLogs` |
| GET | `/phone/users/{userId}/call_logs/sync` | Sync user's call logs | `syncUserCallLogs` |
| DELETE | `/phone/users/{userId}/call_logs/{callLogId}` | Delete a user's call log | `deleteCallLog` |

### Call Queues

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/call_queue_analytics` | List call queue analytics | `callqueueanalytics` |
| GET | `/phone/call_queues` | List call queues | `listCallQueues` |
| POST | `/phone/call_queues` | Create a call queue | `createCallQueue` |
| DELETE | `/phone/call_queues/{callQueueId}` | Delete a call queue | `deleteACallQueue` |
| GET | `/phone/call_queues/{callQueueId}` | Get call queue details | `getACallQueue` |
| PATCH | `/phone/call_queues/{callQueueId}` | Update call queue details | `updateCallQueue` |
| DELETE | `/phone/call_queues/{callQueueId}/members` | Unassign all members | `unassignAllMembers` |
| GET | `/phone/call_queues/{callQueueId}/members` | List call queue members | `listCallQueueMembers` |
| POST | `/phone/call_queues/{callQueueId}/members` | Add members to a call queue | `addMembersToCallQueue` |
| DELETE | `/phone/call_queues/{callQueueId}/members/{memberId}` | Unassign a member | `unassignMemberFromCallQueue` |
| DELETE | `/phone/call_queues/{callQueueId}/phone_numbers` | Unassign all phone numbers | `unassignAPhoneNumCallQueue` |
| POST | `/phone/call_queues/{callQueueId}/phone_numbers` | Assign numbers to a call queue | `assignPhoneToCallQueue` |
| DELETE | `/phone/call_queues/{callQueueId}/phone_numbers/{phoneNumberId}` | Unassign a phone number | `unAssignPhoneNumCallQueue` |
| DELETE | `/phone/call_queues/{callQueueId}/policies/{policyType}` | Delete a CQ policy setting | `removeCQPolicySubSetting` |
| PATCH | `/phone/call_queues/{callQueueId}/policies/{policyType}` | Update a call queue's policy subsetting | `updateCQPolicySubSetting` |
| POST | `/phone/call_queues/{callQueueId}/policies/{policyType}` | Add a policy subsetting to a call queue | `addCQPolicySubSetting` |
| GET | `/phone/call_queues/{callQueueId}/recordings` | Get call queue recordings | `getCallQueueRecordings` |

### Carrier Reseller

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/carrier_reseller/numbers` | List phone numbers | `listCRPhoneNumbers` |
| PATCH | `/phone/carrier_reseller/numbers` | Activate phone numbers | `activeCRPhoneNumbers` |
| POST | `/phone/carrier_reseller/numbers` | Create phone numbers | `createCRPhoneNumbers` |
| DELETE | `/phone/carrier_reseller/numbers/{number}` | Delete a phone number | `deleteCRPhoneNumber` |

### Common Areas

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/common_areas` | List common areas | `listCommonAreas` |
| POST | `/phone/common_areas` | Add a common area | `addCommonArea` |
| POST | `/phone/common_areas/activation_code` | Generate activation codes for common areas | `Generateactivationcodesforcommonareas` |
| GET | `/phone/common_areas/activation_codes` | List activation codes | `listActivationCodes` |
| POST | `/phone/common_areas/template_id/{templateId}` | Apply template to common areas | `ApplyTemplatetoCommonAreas` |
| DELETE | `/phone/common_areas/{commonAreaId}` | Delete a common area | `deleteCommonArea` |
| GET | `/phone/common_areas/{commonAreaId}` | Get common area details | `getACommonArea` |
| PATCH | `/phone/common_areas/{commonAreaId}` | Update common area | `updateCommonArea` |
| POST | `/phone/common_areas/{commonAreaId}/calling_plans` | Assign calling plans to a common area | `assignCallingPlansToCommonArea` |
| DELETE | `/phone/common_areas/{commonAreaId}/calling_plans/{type}` | Unassign a calling plan from the common area | `unassignCallingPlansFromCommonArea` |
| POST | `/phone/common_areas/{commonAreaId}/phone_numbers` | Assign phone numbers to a common area | `assignPhoneNumbersToCommonArea` |
| DELETE | `/phone/common_areas/{commonAreaId}/phone_numbers/{phoneNumberId}` | Unassign phone numbers from common area | `unassignPhoneNumbersFromCommonArea` |
| PATCH | `/phone/common_areas/{commonAreaId}/pin_code` | Update common area pin code | `UpdateCommonAreaPinCode` |
| GET | `/phone/common_areas/{commonAreaId}/settings` | Get common area settings | `getCommonAreaSettings` |
| DELETE | `/phone/common_areas/{commonAreaId}/settings/{settingType}` | Delete common area setting | `deleteCommonAreaSetting` |
| PATCH | `/phone/common_areas/{commonAreaId}/settings/{settingType}` | Update common area setting | `UpdateCommonAreaSetting` |
| POST | `/phone/common_areas/{commonAreaId}/settings/{settingType}` | Add common area setting | `AddCommonAreaSetting` |
