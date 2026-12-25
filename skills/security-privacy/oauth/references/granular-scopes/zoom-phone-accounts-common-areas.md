# Granular OAuth Scopes — Zoom Phone — Accounts to Common Areas

Endpoint-to-scope rows captured from https://developers.zoom.us/docs/integrations/oauth-scopes-granular/ . Index, scope format, and captured-data caveats: `../granular-scopes.md`.

## Zoom Phone

### Accounts

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Delete phone numbers for an account's customized outbound caller ID](/docs/api/rest/reference/phone/methods/#operation/deleteOutboundCallerNumbers) | `phone:delete:customized_number:admin` |
| [Delete phone numbers for an account's customized outbound caller ID](/docs/api/rest/reference/phone/ma/#operation/deleteOutboundCallerNumbers) | `phone:delete:customized_number:master` |
| [Add phone numbers for an account's customized outbound caller ID](/docs/api/rest/reference/phone/methods/#operation/addOutboundCallerNumbers) | `phone:write:customized_number:admin` |
| [Add phone numbers for an account's customized outbound caller ID](/docs/api/rest/reference/phone/ma/#operation/addOutboundCallerNumbers) | `phone:write:customized_number:master` |
| [List an account's customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/methods/#operation/listCustomizeOutboundCallerNumbers) | `phone:read:list_customized_number:admin` |
| [List an account's customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/ma/#operation/listCustomizeOutboundCallerNumbers) | `phone:read:list_customized_number:master` |
| [List an account's Zoom Phone settings](/docs/api/rest/reference/phone/methods/#operation/listZoomPhoneAccountSettings) | `phone:read:list_account_settings:admin` |
| [List an account's Zoom Phone settings](/docs/api/rest/reference/phone/ma/#operation/listZoomPhoneAccountSettings) | `phone:read:list_account_settings:master` |

### Alerts

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Delete an alert setting](/docs/api/rest/reference/phone/methods/#operation/DeleteAnAlertSetting) | `phone:delete:alert_setting:admin` |
| [Delete an alert setting](/docs/api/rest/reference/phone/ma/#operation/DeleteAnAlertSetting) | `phone:delete:alert_setting:master` |
| [Get alert setting details](/docs/api/rest/reference/phone/methods/#operation/GetAlertSettingDetails) | `phone:read:alert_setting:admin` |
| [Get alert setting details](/docs/api/rest/reference/phone/ma/#operation/GetAlertSettingDetails) | `phone:read:alert_setting:master` |
| [List alert settings with paging query](/docs/api/rest/reference/phone/methods/#operation/ListAlertSettingsWithPagingQuery) | `phone:read:list_alert_settings:admin` |
| [List alert settings with paging query](/docs/api/rest/reference/phone/ma/#operation/ListAlertSettingsWithPagingQuery) | `phone:read:list_alert_settings:master` |
| [Add an alert setting](/docs/api/rest/reference/phone/methods/#operation/AddAnAlertSetting) | `phone:write:alert_setting:admin` |
| [Add an alert setting](/docs/api/rest/reference/phone/ma/#operation/AddAnAlertSetting) | `phone:write:alert_setting:master` |
| [Update an alert setting](/docs/api/rest/reference/phone/methods/#operation/UpdateAnAlertSetting) | `phone:patch:alert_setting:admin` |
| [Update an alert setting](/docs/api/rest/reference/phone/ma/#operation/UpdateAnAlertSetting) | `phone:patch:alert_setting:master` |

### Audio Library

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Delete an audio item](/docs/api/rest/reference/phone/methods/#operation/DeleteAudioItem) | `phone:delete:audio`, `phone:delete:audio:admin` |
| [Delete an audio item](/docs/api/rest/reference/phone/ma/#operation/DeleteAudioItem) | `phone:delete:audio:master` |
| [Add audio items](/docs/api/rest/reference/phone/methods/#operation/AddAudioItem) | `phone:write:batch_audios`, `phone:write:batch_audios:admin` |
| [Add audio items](/docs/api/rest/reference/phone/ma/#operation/AddAudioItem) | `phone:write:batch_audios:master` |
| [Update an audio item](/docs/api/rest/reference/phone/methods/#operation/UpdateAudioItem) | `phone:update:audio`, `phone:update:audio:admin` |
| [Update an audio item](/docs/api/rest/reference/phone/ma/#operation/UpdateAudioItem) | `phone:update:audio:master` |
| [Add an audio item for text-to-speech conversion](/docs/api/rest/reference/phone/methods/#operation/AddAnAudio) | `phone:write:audio`, `phone:write:audio:admin` |
| [Add an audio item for text-to-speech conversion](/docs/api/rest/reference/phone/ma/#operation/AddAnAudio) | `phone:write:audio:master` |
| [Get an audio item](/docs/api/rest/reference/phone/methods/#operation/GetAudioItem) | `phone:read:audio`, `phone:read:audio:admin` |
| [Get an audio item](/docs/api/rest/reference/phone/ma/#operation/GetAudioItem) | `phone:read:audio:master` |
| [List audio items](/docs/api/rest/reference/phone/methods/#operation/ListAudioItems) | `phone:read:list_audios`, `phone:read:list_audios:admin` |
| [List audio items](/docs/api/rest/reference/phone/ma/#operation/ListAudioItems) | `phone:read:list_audios:master` |

### Auto Receptionists

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Delete a non-primary auto receptionist](/docs/api/rest/reference/phone/methods/#operation/deleteAutoReceptionist) | `phone:delete:auto_receptionist:admin` |
| [Delete a non-primary auto receptionist](/docs/api/rest/reference/phone/ma/#operation/deleteAutoReceptionist) | `phone:delete:auto_receptionist:master` |
| [Unassign all phone numbers](/docs/api/rest/reference/phone/methods/#operation/unassignAllPhoneNumsAutoReceptionist) | `phone:delete:auto_receptionist_number:admin` |
| [Unassign all phone numbers](/docs/api/rest/reference/phone/ma/#operation/unassignAllPhoneNumsAutoReceptionist) | `phone:delete:auto_receptionist_number:master` |
| [Get an auto receptionist](/docs/api/rest/reference/phone/methods/#operation/getAutoReceptionistDetail) | `phone:read:auto_receptionist:admin` |
| [Get an auto receptionist](/docs/api/rest/reference/phone/ma/#operation/getAutoReceptionistDetail) | `phone:read:auto_receptionist:master` |
| [Unassign a phone number](/docs/api/rest/reference/phone/methods/#operation/unassignAPhoneNumAutoReceptionist) | `phone:delete:auto_receptionist_number:admin` |
| [Unassign a phone number](/docs/api/rest/reference/phone/ma/#operation/unassignAPhoneNumAutoReceptionist) | `phone:delete:auto_receptionist_number:master` |
| [Update an auto receptionist policy](/docs/api/rest/reference/phone/methods/#operation/updateAutoReceptionistPolicy) | `phone:update:auto_receptionist_policy:admin` |
| [Update an auto receptionist policy](/docs/api/rest/reference/phone/ma/#operation/updateAutoReceptionistPolicy) | `phone:update:auto_receptionist_policy:master` |
| [Update an auto receptionist](/docs/api/rest/reference/phone/methods/#operation/updateAutoReceptionist) | `phone:update:auto_receptionist:admin` |
| [Update an auto receptionist](/docs/api/rest/reference/phone/ma/#operation/updateAutoReceptionist) | `phone:update:auto_receptionist:master` |
| [Add a policy subsetting](/docs/api/rest/reference/phone/methods/#operation/AddPolicy) | `phone:write:auto_receptionist_policy:admin` |
| [Add a policy subsetting](/docs/api/rest/reference/phone/ma/#operation/AddPolicy) | `phone:write:auto_receptionist_policy:master` |
| [List auto receptionists](/docs/api/rest/reference/phone/methods/#operation/listAutoReceptionists) | `phone:read:list_auto_receptionists:admin` |
| [List auto receptionists](/docs/api/rest/reference/phone/ma/#operation/listAutoReceptionists) | `phone:read:list_auto_receptionists:master` |
| [Add an auto receptionist](/docs/api/rest/reference/phone/methods/#operation/addAutoReceptionist) | `phone:write:auto_receptionist:admin` |
| [Add an auto receptionist](/docs/api/rest/reference/phone/ma/#operation/addAutoReceptionist) | `phone:write:auto_receptionist:master` |
| [Delete a policy subsetting](/docs/api/rest/reference/phone/methods/#operation/DeletePolicy) | `phone:delete:auto_receptionist_policy:admin` |
| [Delete a policy subsetting](/docs/api/rest/reference/phone/ma/#operation/DeletePolicy) | `phone:delete:auto_receptionist_policy:master` |
| [Assign phone numbers](/docs/api/rest/reference/phone/methods/#operation/assignPhoneNumbersAutoReceptionist) | `phone:write:auto_receptionist_number:admin` |
| [Assign phone numbers](/docs/api/rest/reference/phone/ma/#operation/assignPhoneNumbersAutoReceptionist) | `phone:write:auto_receptionist_number:master` |
| [Get an auto receptionist policy](/docs/api/rest/reference/phone/methods/#operation/getAutoReceptionistsPolicy) | `phone:read:auto_receptionist_policy:admin` |
| [Get an auto receptionist policy](/docs/api/rest/reference/phone/ma/#operation/getAutoReceptionistsPolicy) | `phone:read:auto_receptionist_policy:master` |
| [Update a policy subsetting](/docs/api/rest/reference/phone/methods/#operation/updatePolicy) | `phone:update:auto_receptionist_policy:admin` |
| [Update a policy subsetting](/docs/api/rest/reference/phone/ma/#operation/updatePolicy) | `phone:update:auto_receptionist_policy:master` |

### Billing Account

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get billing account details](/docs/api/rest/reference/phone/methods/#operation/GetABillingAccount) | `phone:read:billing_account:admin` |
| [Get billing account details](/docs/api/rest/reference/phone/ma/#operation/GetABillingAccount) | `phone:read:billing_account:master` |
| [List billing accounts](/docs/api/rest/reference/phone/methods/#operation/listBillingAccount) | `phone:read:list_billing_accounts:admin` |
| [List billing accounts](/docs/api/rest/reference/phone/ma/#operation/listBillingAccount) | `phone:read:list_billing_accounts:master` |

### Blocked List

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update a blocked list](/docs/api/rest/reference/phone/methods/#operation/updateBlockedList) | `phone:update:blocked_list:admin` |
| [Update a blocked list](/docs/api/rest/reference/phone/ma/#operation/updateBlockedList) | `phone:update:blocked_list:master` |
| [List blocked lists](/docs/api/rest/reference/phone/methods/#operation/listBlockedList) | `phone:read:list_blocked_lists:admin` |
| [List blocked lists](/docs/api/rest/reference/phone/ma/#operation/listBlockedList) | `phone:read:list_blocked_lists:master` |
| [Create a blocked list](/docs/api/rest/reference/phone/methods/#operation/addAnumberToBlockedList) | `phone:write:blocked_list:admin` |
| [Create a blocked list](/docs/api/rest/reference/phone/ma/#operation/addAnumberToBlockedList) | `phone:write:blocked_list:master` |
| [Get blocked list details](/docs/api/rest/reference/phone/methods/#operation/getABlockedList) | `phone:read:blocked_list:admin` |
| [Get blocked list details](/docs/api/rest/reference/phone/ma/#operation/getABlockedList) | `phone:read:blocked_list:master` |
| [Delete a blocked list](/docs/api/rest/reference/phone/methods/#operation/deleteABlockedList) | `phone:delete:blocked_list:admin` |
| [Delete a blocked list](/docs/api/rest/reference/phone/ma/#operation/deleteABlockedList) | `phone:delete:blocked_list:master` |

### Call Handling

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update a call handling setting](/docs/api/rest/reference/phone/methods/#operation/updateCallHandling) | `phone:update:call_handling_setting:admin` |
| [Update a call handling setting](/docs/api/rest/reference/phone/ma/#operation/updateCallHandling) | `phone:update:call_handling_setting:master` |
| [Add a call handling setting](/docs/api/rest/reference/phone/methods/#operation/addCallHandling) | `phone:write:call_handling_setting:admin` |
| [Add a call handling setting](/docs/api/rest/reference/phone/ma/#operation/addCallHandling) | `phone:write:call_handling_setting:master` |
| [Delete a call handling setting](/docs/api/rest/reference/phone/methods/#operation/deleteCallHandling) | `phone:delete:call_handling_setting:admin` |
| [Delete a call handling setting](/docs/api/rest/reference/phone/ma/#operation/deleteCallHandling) | `phone:delete:call_handling_setting:master` |
| [Get call handling settings](/docs/api/rest/reference/phone/methods/#operation/getCallHandling) | `phone:read:list_call_handling_settings:admin` |
| [Get call handling settings](/docs/api/rest/reference/phone/ma/#operation/getCallHandling) | `phone:read:list_call_handling_settings:master` |

### Call Logs

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get call log details](/docs/api/rest/reference/phone/methods/#operation/getCallLogDetails) | `phone:read:call_log:admin` |
| [Get call log details](/docs/api/rest/reference/phone/ma/#operation/getCallLogDetails) | `phone:read:call_log:master` |
| [Get account's call history](/docs/api/rest/reference/phone/methods/#operation/accountCallHistory) | `phone:read:list_call_logs:admin` |
| [Get account's call history](/docs/api/rest/reference/phone/ma/#operation/accountCallHistory) | `phone:read:list_call_logs:master` |
| [Get call history](/docs/api/rest/reference/phone/methods/#operation/getCallPath) | `phone:read:call_log:admin` |
| [Get call history](/docs/api/rest/reference/phone/ma/#operation/getCallPath) | `phone:read:call_log:master` |
| [Get call history detail](/docs/api/rest/reference/phone/methods/#operation/getCallHistoryDetail) | `phone:read:call_log:admin` |
| [Get call history detail](/docs/api/rest/reference/phone/ma/#operation/getCallHistoryDetail) | `phone:read:call_log:master` |
| [Delete a user's call log](/docs/api/rest/reference/phone/methods/#operation/deleteCallLog) | `phone:delete:call_log`, `phone:delete:call_log:admin` |
| [Delete a user's call log](/docs/api/rest/reference/phone/ma/#operation/deleteCallLog) | `phone:delete:call_log:master` |
| [Get User AI Call Summary Detail](/docs/api/rest/reference/phone/methods/#operation/getUserAICallSummary) | `phone:read:ai_call_summary`, `phone:read:ai_call_summary:admin` |
| [Get User AI Call Summary Detail](/docs/api/rest/reference/phone/ma/#operation/getUserAICallSummary) | `phone:read:ai_call_summary:master` |
| [Get user's call history](/docs/api/rest/reference/phone/methods/#operation/phoneUserCallHistory) | `phone:read:list_call_logs:admin`, `phone:read:list_call_logs` |
| [Get user's call history](/docs/api/rest/reference/phone/ma/#operation/phoneUserCallHistory) | `phone:read:list_call_logs:master` |
| [Delete a user's call history](/docs/api/rest/reference/phone/methods/#operation/deleteUserCallHistory) | `phone:delete:call_log`, `phone:delete:call_log:admin` |
| [Delete a user's call history](/docs/api/rest/reference/phone/ma/#operation/deleteUserCallHistory) | `phone:delete:call_log:master` |
| [Get account's call logs](/docs/api/rest/reference/phone/methods/#operation/accountCallLogs) | `phone:read:list_call_logs:admin` |
| [Get account's call logs](/docs/api/rest/reference/phone/ma/#operation/accountCallLogs) | `phone:read:list_call_logs:master` |
| [Sync user's call history](/docs/api/rest/reference/phone/methods/#operation/syncUserCallHistory) | `phone:read:list_call_logs`, `phone:read:list_call_logs:admin` |
| [Sync user's call history](/docs/api/rest/reference/phone/ma/#operation/syncUserCallHistory) | `phone:read:list_call_logs:master` |
| [Add a client code to a call history](/docs/api/rest/reference/phone/methods/#operation/addClientCodeToCallHistory) | `phone:update:call_log:admin` |
| [Add a client code to a call history](/docs/api/rest/reference/phone/ma/#operation/addClientCodeToCallHistory) | `phone:update:call_log:master` |
| [Sync user's call logs](/docs/api/rest/reference/phone/methods/#operation/syncUserCallLogs) | `phone:read:list_call_logs`, `phone:read:list_call_logs:admin` |
| [Sync user's call logs](/docs/api/rest/reference/phone/ma/#operation/syncUserCallLogs) | `phone:read:list_call_logs:master` |
| [Get user's call logs](/docs/api/rest/reference/phone/methods/#operation/phoneUserCallLogs) | `phone:read:list_call_logs`, `phone:read:list_call_logs:admin` |
| [Get user's call logs](/docs/api/rest/reference/phone/ma/#operation/phoneUserCallLogs) | `phone:read:list_call_logs:master` |
| [Get call element](/docs/api/rest/reference/phone/methods/#operation/getCallElement) | `phone:read:call_log:admin` |
| [Get call element](/docs/api/rest/reference/phone/ma/#operation/getCallElement) | `phone:read:call_log:master` |
| [Add a client code to a call log](/docs/api/rest/reference/phone/methods/#operation/addClientCodeToCallLog) | `phone:update:call_log:admin` |
| [Add a client code to a call log](/docs/api/rest/reference/phone/ma/#operation/addClientCodeToCallLog) | `phone:update:call_log:master` |

### Call Queues

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update a call queue's policy subsetting](/docs/api/rest/reference/phone/methods/#operation/updateCQPolicySubSetting) | `phone:update:call_queue_policy:admin` |
| [Update a call queue's policy subsetting](/docs/api/rest/reference/phone/ma/#operation/updateCQPolicySubSetting) | `phone:update:call_queue_policy:master` |
| [Get call queue recordings](/docs/api/rest/reference/phone/methods/#operation/getCallQueueRecordings) | `phone:read:list_call_queue_recordings:admin` |
| [Get call queue recordings](/docs/api/rest/reference/phone/ma/#operation/getCallQueueRecordings) | `phone:read:list_call_queue_recordings:master` |
| [Assign numbers to a call queue](/docs/api/rest/reference/phone/methods/#operation/assignPhoneToCallQueue) | `phone:write:call_queue_number:admin` |
| [Assign numbers to a call queue](/docs/api/rest/reference/phone/ma/#operation/assignPhoneToCallQueue) | `phone:write:call_queue_number:master` |
| [List call queue members](/docs/api/rest/reference/phone/methods/#operation/listCallQueueMembers) | `phone:read:list_call_queue_members:admin` |
| [List call queue members](/docs/api/rest/reference/phone/ma/#operation/listCallQueueMembers) | `phone:read:list_call_queue_members:master` |
| [Unassign a member](/docs/api/rest/reference/phone/methods/#operation/unassignMemberFromCallQueue) | `phone:delete:call_queue_member:admin` |
| [Unassign a member](/docs/api/rest/reference/phone/ma/#operation/unassignMemberFromCallQueue) | `phone:delete:call_queue_member:master` |
| [List call queues](/docs/api/rest/reference/phone/methods/#operation/listCallQueues) | `phone:read:list_call_queues:admin` |
| [List call queues](/docs/api/rest/reference/phone/ma/#operation/listCallQueues) | `phone:read:list_call_queues:master` |
| [List call queue analytics](/docs/api/rest/reference/phone/methods/#operation/callqueueanalytics) | `phone:read:list_call_queues:admin` |
| [List call queue analytics](/docs/api/rest/reference/phone/ma/#operation/callqueueanalytics) | `phone:read:list_call_queues:master` |
| [Create a call queue](/docs/api/rest/reference/phone/methods/#operation/createCallQueue) | `phone:write:call_queue:admin` |
| [Create a call queue](/docs/api/rest/reference/phone/ma/#operation/createCallQueue) | `phone:write:call_queue:master` |
| [Unassign all members](/docs/api/rest/reference/phone/methods/#operation/unassignAllMembers) | `phone:delete:call_queue_member:admin` |
| [Unassign all members](/docs/api/rest/reference/phone/ma/#operation/unassignAllMembers) | `phone:delete:call_queue_member:master` |
| [Add a policy subsetting to a call queue](/docs/api/rest/reference/phone/methods/#operation/addCQPolicySubSetting) | `phone:write:call_queue_policy:admin` |
| [Add a policy subsetting to a call queue](/docs/api/rest/reference/phone/ma/#operation/addCQPolicySubSetting) | `phone:write:call_queue_policy:master` |
| [Add members to a call queue](/docs/api/rest/reference/phone/methods/#operation/addMembersToCallQueue) | `phone:write:call_queue_member:admin` |
| [Add members to a call queue](/docs/api/rest/reference/phone/ma/#operation/addMembersToCallQueue) | `phone:write:call_queue_member:master` |
| [Delete a call queue](/docs/api/rest/reference/phone/methods/#operation/deleteACallQueue) | `phone:delete:call_queue:admin` |
| [Delete a call queue](/docs/api/rest/reference/phone/ma/#operation/deleteACallQueue) | `phone:delete:call_queue:master` |
| [Unassign a phone number](/docs/api/rest/reference/phone/methods/#operation/unAssignPhoneNumCallQueue) | `phone:delete:call_queue_number:admin` |
| [Unassign a phone number](/docs/api/rest/reference/phone/ma/#operation/unAssignPhoneNumCallQueue) | `phone:delete:call_queue_number:master` |
| [Get call queue details](/docs/api/rest/reference/phone/methods/#operation/getACallQueue) | `phone:read:call_queue:admin` |
| [Get call queue details](/docs/api/rest/reference/phone/ma/#operation/getACallQueue) | `phone:read:call_queue:master` |
| [Update call queue details](/docs/api/rest/reference/phone/methods/#operation/updateCallQueue) | `phone:update:call_queue:admin` |
| [Unassign all phone numbers](/docs/api/rest/reference/phone/methods/#operation/unassignAPhoneNumCallQueue) | `phone:delete:call_queue_number:admin` |
| [Unassign all phone numbers](/docs/api/rest/reference/phone/ma/#operation/unassignAPhoneNumCallQueue) | `phone:delete:call_queue_number:master` |
| [Delete a CQ policy setting](/docs/api/rest/reference/phone/methods/#operation/removeCQPolicySubSetting) | `phone:delete:call_queue_policy:admin` |
| [Delete a CQ policy setting](/docs/api/rest/reference/phone/ma/#operation/removeCQPolicySubSetting) | `phone:delete:call_queue_policy:master` |

### Carrier Reseller

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List phone numbers](/docs/api/rest/reference/phone/methods/#operation/listCRPhoneNumbers) | `phone:read:list_carrier_numbers:admin` |
| [List phone numbers](/docs/api/rest/reference/phone/ma/#operation/listCRPhoneNumbers) | `phone:read:list_carrier_numbers:master` |
| [Delete a phone number](/docs/api/rest/reference/phone/methods/#operation/deleteCRPhoneNumber) | `phone:delete:carrier_number:admin` |
| [Delete a phone number](/docs/api/rest/reference/phone/ma/#operation/deleteCRPhoneNumber) | `phone:delete:carrier_number:master` |
| [Create phone numbers](/docs/api/rest/reference/phone/methods/#operation/createCRPhoneNumbers) | `phone:write:carrier_number:admin` |
| [Create phone numbers](/docs/api/rest/reference/phone/ma/#operation/createCRPhoneNumbers) | `phone:write:carrier_number:master` |
| [Activate phone numbers](/docs/api/rest/reference/phone/methods/#operation/activeCRPhoneNumbers) | `phone:update:carrier_number:admin` |
| [Activate phone numbers](/docs/api/rest/reference/phone/ma/#operation/activeCRPhoneNumbers) | `phone:update:carrier_number:master` |

### Common Areas

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Assign phone numbers to a common area](/docs/api/rest/reference/phone/methods/#operation/assignPhoneNumbersToCommonArea) | `phone:write:common_area_number:admin` |
| [Assign phone numbers to a common area](/docs/api/rest/reference/phone/ma/#operation/assignPhoneNumbersToCommonArea) | `phone:write:common_area_number:master` |
| [Add a common area](/docs/api/rest/reference/phone/methods/#operation/addCommonArea) | `phone:write:common_area:admin` |
| [Add a common area](/docs/api/rest/reference/phone/ma/#operation/addCommonArea) | `phone:write:common_area:master` |
| [Assign calling plans to a common area](/docs/api/rest/reference/phone/methods/#operation/assignCallingPlansToCommonArea) | `phone:write:common_area_calling_plan:admin` |
| [Assign calling plans to a common area](/docs/api/rest/reference/phone/ma/#operation/assignCallingPlansToCommonArea) | `phone:write:common_area_calling_plan:master` |
| [List common areas](/docs/api/rest/reference/phone/methods/#operation/listCommonAreas) | `phone:read:common_area:admin` |
| [List common areas](/docs/api/rest/reference/phone/ma/#operation/listCommonAreas) | `phone:read:common_area:master` |
| [Delete common area setting](/docs/api/rest/reference/phone/methods/#operation/deleteCommonAreaSetting) | `phone:delete:common_area_setting:admin` |
| [Delete common area setting](/docs/api/rest/reference/phone/ma/#operation/deleteCommonAreaSetting) | `phone:delete:common_area_setting:master` |
| [Apply template to common areas](/docs/api/rest/reference/phone/methods/#operation/ApplyTemplatetoCommonAreas) | `phone:write:apply_template_to_common_areas:admin` |
| [Apply template to common areas](/docs/api/rest/reference/phone/ma/#operation/ApplyTemplatetoCommonAreas) | `phone:write:apply_template_to_common_areas:master` |
| [Delete a common area](/docs/api/rest/reference/phone/methods/#operation/deleteCommonArea) | `phone:delete:common_area:admin` |
| [Delete a common area](/docs/api/rest/reference/phone/ma/#operation/deleteCommonArea) | `phone:delete:common_area:master` |
| [Get common area details](/docs/api/rest/reference/phone/methods/#operation/getACommonArea) | `phone:read:common_area:admin` |
| [Get common area details](/docs/api/rest/reference/phone/ma/#operation/getACommonArea) | `phone:read:common_area:master` |
| [Get common area settings](/docs/api/rest/reference/phone/methods/#operation/getCommonAreaSettings) | `phone:read:list_common_area_settings:admin` |
| [Get common area settings](/docs/api/rest/reference/phone/ma/#operation/getCommonAreaSettings) | `phone:read:list_common_area_settings:master` |
| [Unassign a calling plan from the common area](/docs/api/rest/reference/phone/methods/#operation/unassignCallingPlansFromCommonArea) | `phone:delete:common_area_calling_plan:admin` |
| [Unassign a calling plan from the common area](/docs/api/rest/reference/phone/ma/#operation/unassignCallingPlansFromCommonArea) | `phone:delete:common_area_calling_plan:master` |
| [Add common area setting](/docs/api/rest/reference/phone/methods/#operation/AddCommonAreaSetting) | `phone:write:common_area_setting:admin` |
| [Add common area setting](/docs/api/rest/reference/phone/ma/#operation/AddCommonAreaSetting) | `phone:write:common_area_setting:master` |
| [List activation codes](/docs/api/rest/reference/phone/methods/#operation/listActivationCodes) | `phone:read:list_common_area_activation_codes:admin` |
| [List activation codes](/docs/api/rest/reference/phone/ma/#operation/listActivationCodes) | `phone:read:list_common_area_activation_codes:master` |
| [Generate activation codes for common areas](/docs/api/rest/reference/phone/methods/#operation/Generateactivationcodesforcommonareas) | `phone:write:common_area:admin` |
| [Generate activation codes for common areas](/docs/api/rest/reference/phone/ma/#operation/Generateactivationcodesforcommonareas) | `phone:write:common_area:master` |
| [Unassign phone numbers from common area](/docs/api/rest/reference/phone/methods/#operation/unassignPhoneNumbersFromCommonArea) | `phone:delete:common_area_number:admin` |
| [Unassign phone numbers from common area](/docs/api/rest/reference/phone/ma/#operation/unassignPhoneNumbersFromCommonArea) | `phone:delete:common_area_number:master` |
| [Update common area](/docs/api/rest/reference/phone/methods/#operation/updateCommonArea) | `phone:update:common_area:admin` |
| [Update common area](/docs/api/rest/reference/phone/ma/#operation/updateCommonArea) | `phone:update:common_area:master` |
| [Update common area pin code](/docs/api/rest/reference/phone/methods/#operation/UpdateCommonAreaPinCode) | `phone:update:common_area:admin` |
| [Update common area pin code](/docs/api/rest/reference/phone/ma/#operation/UpdateCommonAreaPinCode) | `phone:update:common_area:master` |
| [Update common area setting](/docs/api/rest/reference/phone/methods/#operation/UpdateCommonAreaSetting) | `phone:update:common_area_setting:admin` |
| [Update common area setting](/docs/api/rest/reference/phone/ma/#operation/UpdateCommonAreaSetting) | `phone:update:common_area_setting:master` |
