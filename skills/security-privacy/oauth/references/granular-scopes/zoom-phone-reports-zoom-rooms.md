# Granular OAuth Scopes — Zoom Phone — Reports to Zoom Rooms

Endpoint-to-scope rows captured from https://developers.zoom.us/docs/integrations/oauth-scopes-granular/ . Index, scope format, and captured-data caveats: `../granular-scopes.md`.

## Zoom Phone

### Reports

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get SMS/MMS charges usage report](/docs/api/rest/reference/phone/methods/#operation/GetSMSChargesUsageReport) | `phone:read:sms_charges:admin` |
| [Get SMS/MMS charges usage report](/docs/api/rest/reference/phone/ma/#operation/GetSMSChargesUsageReport) | `phone:read:sms_charges:master` |
| [Get fax charges usage report](/docs/api/rest/reference/phone/methods/#operation/Getfaxchargesusagereport) | `phone:read:fax_charges:admin` |
| [Get fax charges usage report](/docs/api/rest/reference/phone/ma/#operation/Getfaxchargesusagereport) | `phone:read:fax_charges:master` |
| [Get operation logs report](/docs/api/rest/reference/phone/methods/#operation/getPSOperationLogs) | `phone:read:operation_logs:admin` |
| [Get operation logs report](/docs/api/rest/reference/phone/ma/#operation/getPSOperationLogs) | `phone:read:operation_logs:master` |
| [Get call charges usage report](/docs/api/rest/reference/phone/methods/#operation/GetCallChargesUsageReport) | `phone:read:call_charges:admin` |
| [Get call charges usage report](/docs/api/rest/reference/phone/ma/#operation/GetCallChargesUsageReport) | `phone:read:call_charges:master` |

### Routing Rules

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Update directory backup routing rule](/docs/api/rest/reference/phone/methods/#operation/updateRoutingRule) | `phone:update:routing_rule:admin` |
| [Update directory backup routing rule](/docs/api/rest/reference/phone/ma/#operation/updateRoutingRule) | `phone:update:routing_rule:master` |
| [List directory backup routing rules](/docs/api/rest/reference/phone/methods/#operation/listRoutingRule) | `phone:read:list_routing_rules:admin` |
| [List directory backup routing rules](/docs/api/rest/reference/phone/ma/#operation/listRoutingRule) | `phone:read:list_routing_rules:master` |
| [Add directory backup routing rule](/docs/api/rest/reference/phone/methods/#operation/addRoutingRule) | `phone:write:routing_rule:admin` |
| [Add directory backup routing rule](/docs/api/rest/reference/phone/ma/#operation/addRoutingRule) | `phone:write:routing_rule:master` |
| [Get directory backup routing rule](/docs/api/rest/reference/phone/methods/#operation/getRoutingRule) | `phone:read:routing_rule:admin` |
| [Get directory backup routing rule](/docs/api/rest/reference/phone/ma/#operation/getRoutingRule) | `phone:read:routing_rule:master` |
| [Delete directory backup routing rule](/docs/api/rest/reference/phone/methods/#operation/deleteRoutingRule) | `phone:delete:routing_rule:admin` |
| [Delete directory backup routing rule](/docs/api/rest/reference/phone/ma/#operation/deleteRoutingRule) | `phone:delete:routing_rule:master` |

### SMS

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List user's SMS sessions in descending order](/docs/api/rest/reference/phone/methods/#operation/GetSmsSessions) | `phone:read:sms_session`, `phone:read:sms_session:admin` |
| [List user's SMS sessions in descending order](/docs/api/rest/reference/phone/ma/#operation/GetSmsSessions) | `phone:read:sms_session:master` |
| [Sync SMS by session ID](/docs/api/rest/reference/phone/methods/#operation/smsSessionSync) | `phone:read:sms_session`, `phone:read:sms_session:admin` |
| [Sync SMS by session ID](/docs/api/rest/reference/phone/ma/#operation/smsSessionSync) | `phone:read:sms_session:master` |
| [Get SMS by message ID](/docs/api/rest/reference/phone/methods/#operation/smsByMessageId) | `phone:read:sms_message`, `phone:read:sms_message:admin` |
| [Get SMS by message ID](/docs/api/rest/reference/phone/ma/#operation/smsByMessageId) | `phone:read:sms_message:master` |
| [Get user's SMS sessions](/docs/api/rest/reference/phone/methods/#operation/userSmsSession) | `phone:read:list_sms_sessions`, `phone:read:list_sms_sessions:admin` |
| [Get user's SMS sessions](/docs/api/rest/reference/phone/ma/#operation/userSmsSession) | `phone:read:list_sms_sessions:master` |
| [Get SMS session details](/docs/api/rest/reference/phone/methods/#operation/smsSessionDetails) | `phone:read:sms_session`, `phone:read:sms_session:admin` |
| [Get SMS session details](/docs/api/rest/reference/phone/ma/#operation/smsSessionDetails) | `phone:read:sms_session:master` |
| [Post SMS message](/docs/api/rest/reference/phone/methods/#operation/postSmsMessage) | `phone:read:sms_message`, `phone:read:sms_message:admin` |
| [Get account's SMS sessions](/docs/api/rest/reference/phone/methods/#operation/accountSmsSession) | `phone:read:list_sms_sessions`, `phone:read:list_sms_sessions:admin` |
| [Get account's SMS sessions](/docs/api/rest/reference/phone/ma/#operation/accountSmsSession) | `phone:read:list_sms_sessions:master` |

### SMS Campaign

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Unassign a phone number](/docs/api/rest/reference/phone/methods/#operation/unassignCampaignPhoneNumber) | `phone:delete:sms_campaign_number:admin` |
| [Unassign a phone number](/docs/api/rest/reference/phone/ma/#operation/unassignCampaignPhoneNumber) | `phone:delete:sms_campaign_number:master` |
| [List user's opt statuses of phone numbers](/docs/api/rest/reference/phone/methods/#operation/getUserNumberCampaignOptStatus) | `phone:read:sms_campaign_number_opt_status`, `phone:read:sms_campaign_number_opt_status:admin` |
| [List user's opt statuses of phone numbers](/docs/api/rest/reference/phone/ma/#operation/getUserNumberCampaignOptStatus) | `phone:read:sms_campaign_number_opt_status:master` |
| [List opt statuses of phone numbers assigned to SMS campaign](/docs/api/rest/reference/phone/methods/#operation/getNumberCampaignOptStatus) | `phone:read:sms_campaign_number_opt_status:admin` |
| [List opt statuses of phone numbers assigned to SMS campaign](/docs/api/rest/reference/phone/ma/#operation/getNumberCampaignOptStatus) | `phone:read:sms_campaign_number_opt_status:master` |
| [Assign a phone number to SMS campaign](/docs/api/rest/reference/phone/methods/#operation/assignCampaignPhoneNumbers) | `phone:write:sms_campaign_number:admin` |
| [Assign a phone number to SMS campaign](/docs/api/rest/reference/phone/ma/#operation/assignCampaignPhoneNumbers) | `phone:write:sms_campaign_number:master` |
| [List SMS campaigns](/docs/api/rest/reference/phone/methods/#operation/listAccountSMSCampaigns) | `phone:read:list_sms_campaigns:admin` |
| [List SMS campaigns](/docs/api/rest/reference/phone/ma/#operation/listAccountSMSCampaigns) | `phone:read:list_sms_campaigns:master` |
| [Update opt statuses of phone numbers assigned to SMS campaign](/docs/api/rest/reference/phone/methods/#operation/updateNumberCampaignOptStatus) | `phone:update:sms_campaign_number_opt_status:admin` |
| [Update opt statuses of phone numbers assigned to SMS campaign](/docs/api/rest/reference/phone/ma/#operation/updateNumberCampaignOptStatus) | `phone:update:sms_campaign_number_opt_status:master` |
| [Get an SMS campaign](/docs/api/rest/reference/phone/methods/#operation/GetSMSCampaign) | `phone:read:sms_campaign:admin` |
| [Get an SMS campaign](/docs/api/rest/reference/phone/ma/#operation/GetSMSCampaign) | `phone:read:sms_campaign:master` |

### SMS Consent

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List opt statuses of phone numbers assigned to SMS consent](/docs/api/rest/reference/phone/methods/#operation/getNumberConsentOptStatus) | `phone:read:sms_consent_number_opt_status:admin` |
| [List opt statuses of phone numbers assigned to SMS consent](/docs/api/rest/reference/phone/ma/#operation/getNumberConsentOptStatus) | `phone:read:sms_consent_number_opt_status:master` |

### Setting Templates

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Add a setting template](/docs/api/rest/reference/phone/methods/#operation/addSettingTemplate) | `phone:write:setting_template:admin` |
| [Add a setting template](/docs/api/rest/reference/phone/ma/#operation/addSettingTemplate) | `phone:write:setting_template:master` |
| [Get setting template details](/docs/api/rest/reference/phone/methods/#operation/getSettingTemplate) | `phone:read:setting_template:admin` |
| [Get setting template details](/docs/api/rest/reference/phone/ma/#operation/getSettingTemplate) | `phone:read:setting_template:master` |
| [Update a setting template](/docs/api/rest/reference/phone/methods/#operation/updateSettingTemplate) | `phone:update:setting_template:admin` |
| [Update a setting template](/docs/api/rest/reference/phone/ma/#operation/updateSettingTemplate) | `phone:update:setting_template:master` |
| [List setting templates](/docs/api/rest/reference/phone/methods/#operation/listSettingTemplates) | `phone:read:list_setting_templates:admin` |
| [List setting templates](/docs/api/rest/reference/phone/ma/#operation/listSettingTemplates) | `phone:read:list_setting_templates:master` |

### Settings

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List ported numbers](/docs/api/rest/reference/phone/methods/#operation/listPortedNumbers) | `phone:read:list_ported_numbers:admin` |
| [List ported numbers](/docs/api/rest/reference/phone/ma/#operation/listPortedNumbers) | `phone:read:list_ported_numbers:master` |
| [Update account policy](/docs/api/rest/reference/phone/methods/#operation/updateAccountPolicy) | `phone:update:policy:admin` |
| [Update account policy](/docs/api/rest/reference/phone/ma/#operation/updateAccountPolicy) | `phone:update:policy:master` |
| [List SIP groups](/docs/api/rest/reference/phone/methods/#operation/listSipGroups) | `phone:read:list_sip_groups:admin` |
| [List SIP groups](/docs/api/rest/reference/phone/ma/#operation/listSipGroups) | `phone:read:list_sip_groups:master` |
| [Get ported numbers details](/docs/api/rest/reference/phone/methods/#operation/getPortedNumbersDetails) | `phone:read:ported_number:admin` |
| [Get ported numbers details](/docs/api/rest/reference/phone/ma/#operation/getPortedNumbersDetails) | `phone:read:ported_number:master` |
| [List BYOC SIP trunks](/docs/api/rest/reference/phone/methods/#operation/listBYOCSIPTrunk) | `phone:read:list_sip_trunks:admin` |
| [List BYOC SIP trunks](/docs/api/rest/reference/phone/ma/#operation/listBYOCSIPTrunk) | `phone:read:list_sip_trunks:master` |
| [Update phone account settings](/docs/api/rest/reference/phone/methods/#operation/updatePhoneSettings) | `phone:update:settings:admin` |
| [Update phone account settings](/docs/api/rest/reference/phone/ma/#operation/updatePhoneSettings) | `phone:update:settings:master` |
| [Get account policy details](/docs/api/rest/reference/phone/methods/#operation/GetAccountPolicyDetails) | `phone:read:policy:admin` |
| [Get account policy details](/docs/api/rest/reference/phone/ma/#operation/GetAccountPolicyDetails) | `phone:read:policy:master` |
| [Get phone account settings](/docs/api/rest/reference/phone/methods/#operation/phoneSetting) | `phone:read:settings:admin` |
| [Get phone account settings](/docs/api/rest/reference/phone/ma/#operation/phoneSetting) | `phone:read:settings:master` |

### Shared Line Appearance

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [List shared line appearances](/docs/api/rest/reference/phone/methods/#operation/listSharedLineAppearances) | `phone:read:list_shared_line_appearances:admin` |
| [List shared line appearances](/docs/api/rest/reference/phone/ma/#operation/listSharedLineAppearances) | `phone:read:list_shared_line_appearances:master` |

### Shared Line Group

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Unassign a member from a shared line group](/docs/api/rest/reference/phone/methods/#operation/deleteAMemberSLG) | `phone:delete:shared_line_member:admin` |
| [Unassign a member from a shared line group](/docs/api/rest/reference/phone/ma/#operation/deleteAMemberSLG) | `phone:delete:shared_line_member:master` |
| [Assign phone numbers](/docs/api/rest/reference/phone/methods/#operation/assignPhoneNumbersSLG) | `phone:write:shared_line_group_number:admin` |
| [Assign phone numbers](/docs/api/rest/reference/phone/ma/#operation/assignPhoneNumbersSLG) | `phone:write:shared_line_group_number:master` |
| [Unassign members from a shared line group](/docs/api/rest/reference/phone/methods/#operation/deleteMembersOfSLG) | `phone:delete:shared_line_member:admin` |
| [Unassign members from a shared line group](/docs/api/rest/reference/phone/ma/#operation/deleteMembersOfSLG) | `phone:delete:shared_line_member:master` |
| [Unassign all phone numbers](/docs/api/rest/reference/phone/methods/#operation/deletePhoneNumbersSLG) | `phone:delete:shared_line_group_number:admin` |
| [Unassign all phone numbers](/docs/api/rest/reference/phone/ma/#operation/deletePhoneNumbersSLG) | `phone:delete:shared_line_group_number:master` |
| [Add a policy setting to a shared line group](/docs/api/rest/reference/phone/methods/#operation/addSLGPolicySubSetting) | `phone:write:shared_line_group_policy:admin` |
| [Add a policy setting to a shared line group](/docs/api/rest/reference/phone/ma/#operation/addSLGPolicySubSetting) | `phone:write:shared_line_group_policy:master` |
| [Add members to a shared line group](/docs/api/rest/reference/phone/methods/#operation/addMembersToSharedLineGroup) | `phone:write:shared_line_member:admin` |
| [Add members to a shared line group](/docs/api/rest/reference/phone/ma/#operation/addMembersToSharedLineGroup) | `phone:write:shared_line_member:master` |
| [Update a shared line group policy](/docs/api/rest/reference/phone/methods/#operation/updateSharedLineGroupPolicy) | `phone:update:shared_line_group_policy:admin` |
| [Update a shared line group policy](/docs/api/rest/reference/phone/ma/#operation/updateSharedLineGroupPolicy) | `phone:update:shared_line_group_policy:master` |
| [Update an SLG policy setting](/docs/api/rest/reference/phone/methods/#operation/updateSLGPolicySubSetting) | `phone:update:shared_line_group_policy:admin` |
| [Update an SLG policy setting](/docs/api/rest/reference/phone/ma/#operation/updateSLGPolicySubSetting) | `phone:update:shared_line_group_policy:master` |
| [Update a shared line group](/docs/api/rest/reference/phone/methods/#operation/updateASharedLineGroup) | `phone:update:shared_line_group:admin` |
| [Update a shared line group](/docs/api/rest/reference/phone/ma/#operation/updateASharedLineGroup) | `phone:update:shared_line_group:master` |
| [Unassign a phone number](/docs/api/rest/reference/phone/methods/#operation/deleteAPhoneNumberSLG) | `phone:delete:shared_line_group_number:admin` |
| [Unassign a phone number](/docs/api/rest/reference/phone/ma/#operation/deleteAPhoneNumberSLG) | `phone:delete:shared_line_group_number:master` |
| [Get a shared line group policy](/docs/api/rest/reference/phone/methods/#operation/getSharedLineGroupPolicy) | `phone:read:shared_line_group_policy:admin` |
| [Get a shared line group policy](/docs/api/rest/reference/phone/ma/#operation/getSharedLineGroupPolicy) | `phone:read:shared_line_group_policy:master` |
| [Get a shared line group](/docs/api/rest/reference/phone/methods/#operation/getASharedLineGroup) | `phone:read:shared_line_group:admin` |
| [Get a shared line group](/docs/api/rest/reference/phone/ma/#operation/getASharedLineGroup) | `phone:read:shared_line_group:master` |
| [The list of shared line groups](/docs/api/rest/reference/phone/methods/#operation/listSharedLineGroups) | `phone:read:list_shared_line_groups:admin` |
| [The list of shared line groups](/docs/api/rest/reference/phone/ma/#operation/listSharedLineGroups) | `phone:read:list_shared_line_groups:master` |
| [Delete a shared line group](/docs/api/rest/reference/phone/methods/#operation/deleteASharedLineGroup) | `phone:delete:shared_line_group:admin` |
| [Delete a shared line group](/docs/api/rest/reference/phone/ma/#operation/deleteASharedLineGroup) | `phone:delete:shared_line_group:master` |
| [Delete an SLG policy setting](/docs/api/rest/reference/phone/methods/#operation/removeSLGPolicySubSetting) | `phone:delete:shared_line_group_policy:admin` |
| [Delete an SLG policy setting](/docs/api/rest/reference/phone/ma/#operation/removeSLGPolicySubSetting) | `phone:delete:shared_line_group_policy:master` |
| [Create a shared line group](/docs/api/rest/reference/phone/methods/#operation/createASharedLineGroup) | `phone:write:shared_line_group:admin` |
| [Create a shared line group](/docs/api/rest/reference/phone/ma/#operation/createASharedLineGroup) | `phone:write:shared_line_group:master` |

### Sites

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get a phone site setting](/docs/api/rest/reference/phone/methods/#operation/getSiteSettingForType) | `phone:read:site_setting:admin` |
| [Get a phone site setting](/docs/api/rest/reference/phone/ma/#operation/getSiteSettingForType) | `phone:read:site_setting:master` |
| [Add a site setting](/docs/api/rest/reference/phone/methods/#operation/addSiteSetting) | `phone:write:site_setting:admin` |
| [Add a site setting](/docs/api/rest/reference/phone/ma/#operation/addSiteSetting) | `phone:write:site_setting:master` |
| [Update the site setting](/docs/api/rest/reference/phone/methods/#operation/updateSiteSetting) | `phone:update:site_setting:admin` |
| [Update the site setting](/docs/api/rest/reference/phone/ma/#operation/updateSiteSetting) | `phone:update:site_setting:master` |
| [Delete a phone site](/docs/api/rest/reference/phone/methods/#operation/deletePhoneSite) | `phone:delete:site:admin` |
| [Delete a phone site](/docs/api/rest/reference/phone/ma/#operation/deletePhoneSite) | `phone:delete:site:master` |
| [Create a phone site](/docs/api/rest/reference/phone/methods/#operation/createPhoneSite) | `phone:write:site:admin` |
| [Create a phone site](/docs/api/rest/reference/phone/ma/#operation/createPhoneSite) | `phone:write:site:master` |
| [Add customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/methods/#operation/addSiteOutboundCallerNumbers) | `phone:write:site_customized_number:admin` |
| [Add customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/ma/#operation/addSiteOutboundCallerNumbers) | `phone:write:site_customized_number:master` |
| [Remove customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/methods/#operation/deleteSiteOutboundCallerNumbers) | `phone:delete:site_customized_number:admin` |
| [Remove customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/ma/#operation/deleteSiteOutboundCallerNumbers) | `phone:delete:site_customized_number:master` |
| [Get phone site details](/docs/api/rest/reference/phone/methods/#operation/getASite) | `phone:read:site:admin` |
| [Get phone site details](/docs/api/rest/reference/phone/ma/#operation/getASite) | `phone:read:site:master` |
| [Delete a site setting](/docs/api/rest/reference/phone/methods/#operation/deleteSiteSetting) | `phone:delete:site_setting:admin` |
| [Delete a site setting](/docs/api/rest/reference/phone/ma/#operation/deleteSiteSetting) | `phone:delete:site_setting:master` |
| [Update phone site details](/docs/api/rest/reference/phone/methods/#operation/updateSiteDetails) | `phone:update:site:admin` |
| [Update phone site details](/docs/api/rest/reference/phone/ma/#operation/updateSiteDetails) | `phone:update:site:master` |
| [List customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/methods/#operation/listSiteCustomizeOutboundCallerNumbers) | `phone:read:list_site_customized_number:admin` |
| [List customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/ma/#operation/listSiteCustomizeOutboundCallerNumbers) | `phone:read:list_site_customized_number:master` |
| [List phone sites](/docs/api/rest/reference/phone/methods/#operation/listPhoneSites) | `phone:read:list_sites:admin` |
| [List phone sites](/docs/api/rest/reference/phone/ma/#operation/listPhoneSites) | `phone:read:list_sites:master` |

### Users

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Unassign user's calling plan](/docs/api/rest/reference/phone/methods/#operation/unassignCallingPlan) | `phone:delete:users_calling_plan`, `phone:delete:users_calling_plan:admin` |
| [Unassign user's calling plan](/docs/api/rest/reference/phone/ma/#operation/unassignCallingPlan) | `phone:delete:users_calling_plan:master` |
| [Get a user's profile](/docs/api/rest/reference/phone/methods/#operation/phoneUser) | `phone:read:user`, `phone:read:user:admin` |
| [Get a user's profile](/docs/api/rest/reference/phone/ma/#operation/phoneUser) | `phone:read:user:master` |
| [List phone users](/docs/api/rest/reference/phone/methods/#operation/listPhoneUsers) | `phone:read:list_users:admin` |
| [List phone users](/docs/api/rest/reference/phone/ma/#operation/listPhoneUsers) | `phone:read:list_users:master` |
| [Update user's calling plan](/docs/api/rest/reference/phone/methods/#operation/updateCallingPlan) | `phone:update:calling_plan`, `phone:update:calling_plan:admin` |
| [Update user's calling plan](/docs/api/rest/reference/phone/ma/#operation/updateCallingPlan) | `phone:update:calling_plan:master` |
| [Update multiple users' properties in batch](/docs/api/rest/reference/phone/methods/#operation/updateUsersPropertiesInBatch) | `phone:update:batch_users:admin` |
| [Update multiple users' properties in batch](/docs/api/rest/reference/phone/ma/#operation/updateUsersPropertiesInBatch) | `phone:update:batch_users:master` |
| [Assign calling plan to a user](/docs/api/rest/reference/phone/methods/#operation/assignCallingPlan) | `phone:write:calling_plan`, `phone:write:calling_plan:admin` |
| [Assign calling plan to a user](/docs/api/rest/reference/phone/ma/#operation/assignCallingPlan) | `phone:write:calling_plan:master` |
| [Get user policy details](/docs/api/rest/reference/phone/methods/#operation/GetUserPolicyDetails) | `phone:read:user_policy:admin` |
| [Get user policy details](/docs/api/rest/reference/phone/ma/#operation/GetUserPolicyDetails) | `phone:read:user_policy:master` |
| [List users' phone numbers for a customized outbound caller ID](/docs/api/rest/reference/phone/methods/#operation/listUserCustomizeOutboundCallerNumbers) | `phone:read:list_user_customized_number`, `phone:read:list_user_customized_number:admin` |
| [List users' phone numbers for a customized outbound caller ID](/docs/api/rest/reference/phone/ma/#operation/listUserCustomizeOutboundCallerNumbers) | `phone:read:list_user_customized_number:master` |
| [Get a user's profile settings](/docs/api/rest/reference/phone/methods/#operation/phoneUserSettings) | `phone:read:user_setting:admin`, `phone:read:user_setting` |
| [Get a user's profile settings](/docs/api/rest/reference/phone/ma/#operation/phoneUserSettings) | `phone:read:user_setting:master` |
| [Update user policy](/docs/api/rest/reference/phone/methods/#operation/updateUserPolicy) | `phone:update:user_policy:admin` |
| [Update user policy](/docs/api/rest/reference/phone/ma/#operation/updateUserPolicy) | `phone:update:user_policy:master` |
| [Remove users' customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/methods/#operation/deleteUserOutboundCallerNumbers) | `phone:delete:user_customized_number`, `phone:delete:user_customized_number:admin` |
| [Remove users' customized outbound caller ID phone numbers](/docs/api/rest/reference/phone/ma/#operation/deleteUserOutboundCallerNumbers) | `phone:delete:user_customized_number:master` |
| [Update a user's profile settings](/docs/api/rest/reference/phone/methods/#operation/updateUserSettings) | `phone:update:user_setting`, `phone:update:user_setting:admin` |
| [Update a user's profile settings](/docs/api/rest/reference/phone/ma/#operation/updateUserSettings) | `phone:update:user_setting:master` |
| [Add a user's shared access setting](/docs/api/rest/reference/phone/methods/#operation/addUserSetting) | `phone:write:shared_setting`, `phone:write:shared_setting:admin` |
| [Add a user's shared access setting](/docs/api/rest/reference/phone/ma/#operation/addUserSetting) | `phone:write:shared_setting:master` |
| [Batch add users](/docs/api/rest/reference/phone/methods/#operation/batchAddUsers) | `phone:write:batch_users:admin` |
| [Batch add users](/docs/api/rest/reference/phone/ma/#operation/batchAddUsers) | `phone:write:batch_users:master` |
| [Update a user's shared access setting](/docs/api/rest/reference/phone/methods/#operation/updateUserSetting) | `phone:update:shared_setting`, `phone:update:shared_setting:admin` |
| [Update a user's shared access setting](/docs/api/rest/reference/phone/ma/#operation/updateUserSetting) | `phone:update:shared_setting:master` |
| [Delete a user's shared access setting](/docs/api/rest/reference/phone/methods/#operation/deleteUserSetting) | `phone:delete:shared_setting`, `phone:delete:shared_setting:admin` |
| [Delete a user's shared access setting](/docs/api/rest/reference/phone/ma/#operation/deleteUserSetting) | `phone:delete:shared_setting:master` |
| [Update a user's profile](/docs/api/rest/reference/phone/methods/#operation/updateUserProfile) | `phone:update:user`, `phone:update:user:admin` |
| [Update a user's profile](/docs/api/rest/reference/phone/ma/#operation/updateUserProfile) | `phone:update:user:master` |
| [Add phone numbers for users' customized outbound caller ID](/docs/api/rest/reference/phone/methods/#operation/addUserOutboundCallerNumbers) | `phone:write:user_customized_number`, `phone:write:user_customized_number:admin` |
| [Add phone numbers for users' customized outbound caller ID](/docs/api/rest/reference/phone/ma/#operation/addUserOutboundCallerNumbers) | `phone:write:user_customized_number:master` |

### Voicemails

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get user's voicemails](/docs/api/rest/reference/phone/methods/#operation/phoneUserVoiceMails) | `phone:read:list_voicemails`, `phone:read:list_voicemails:admin` |
| [Get user's voicemails](/docs/api/rest/reference/phone/ma/#operation/phoneUserVoiceMails) | `phone:read:list_voicemails:master` |
| [Update Voicemail Read Status](/docs/api/rest/reference/phone/methods/#operation/updateVoicemailReadStatus) | `phone:update:voicemail`, `phone:update:voicemail:admin` |
| [Update Voicemail Read Status](/docs/api/rest/reference/phone/ma/#operation/updateVoicemailReadStatus) | `phone:update:voicemail:master` |
| [Get account voicemails](/docs/api/rest/reference/phone/methods/#operation/accountVoiceMails) | `phone:read:list_voicemails:admin` |
| [Get account voicemails](/docs/api/rest/reference/phone/ma/#operation/accountVoiceMails) | `phone:read:list_voicemails:master` |
| [Get user voicemail details from a call log](/docs/api/rest/reference/phone/methods/#operation/getVoicemailDetailsByCallIdOrCallLogId) | `phone:read:voicemail`, `phone:read:voicemail:admin` |
| [Get user voicemail details from a call log](/docs/api/rest/reference/phone/ma/#operation/getVoicemailDetailsByCallIdOrCallLogId) | `phone:read:voicemail:master` |
| [Get voicemail details](/docs/api/rest/reference/phone/methods/#operation/getVoicemailDetails) | `phone:read:voicemail`, `phone:read:voicemail:admin` |
| [Get voicemail details](/docs/api/rest/reference/phone/ma/#operation/getVoicemailDetails) | `phone:read:voicemail:master` |
| [Download a phone voicemail](/docs/api/rest/reference/phone/methods/#operation/phoneDownloadVoicemailFile) | `phone:read:voicemail:admin`, `phone:read:voicemail` |
| [Download a phone voicemail](/docs/api/rest/reference/phone/ma/#operation/phoneDownloadVoicemailFile) | `phone:read:voicemail:master` |
| [Delete a voicemail](/docs/api/rest/reference/phone/methods/#operation/deleteVoicemail) | `phone:delete:voicemail`, `phone:delete:voicemail:admin` |
| [Delete a voicemail](/docs/api/rest/reference/phone/ma/#operation/deleteVoicemail) | `phone:delete:voicemail:master` |

### Zoom Rooms

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Remove a phone number from a Zoom Room](/docs/api/rest/reference/phone/methods/#operation/UnassignPhoneNumberFromZoomRoom) | `phone:delete:room_phone_number:admin` |
| [Remove a phone number from a Zoom Room](/docs/api/rest/reference/phone/ma/#operation/UnassignPhoneNumberFromZoomRoom) | `phone:delete:room_phone_number:master` |
| [Assign calling plans to a Zoom Room](/docs/api/rest/reference/phone/methods/#operation/assignCallingPlanToRoom) | `phone:write:room_calling_plan:admin` |
| [Assign calling plans to a Zoom Room](/docs/api/rest/reference/phone/ma/#operation/assignCallingPlanToRoom) | `phone:write:room_calling_plan:master` |
| [Add a Zoom Room to a Zoom Phone](/docs/api/rest/reference/phone/methods/#operation/addZoomRoom) | `phone:write:room:admin` |
| [Add a Zoom Room to a Zoom Phone](/docs/api/rest/reference/phone/ma/#operation/addZoomRoom) | `phone:write:room:master` |
| [Update a Zoom Room under Zoom Phone license](/docs/api/rest/reference/phone/methods/#operation/updateZoomRoom) | `phone:update:room:admin` |
| [Update a Zoom Room under Zoom Phone license](/docs/api/rest/reference/phone/ma/#operation/updateZoomRoom) | `phone:update:room:master` |
| [Assign phone numbers to a Zoom Room](/docs/api/rest/reference/phone/methods/#operation/assignPhoneNumberToZoomRoom) | `phone:write:room_phone_number:admin` |
| [Assign phone numbers to a Zoom Room](/docs/api/rest/reference/phone/ma/#operation/assignPhoneNumberToZoomRoom) | `phone:write:room_phone_number:master` |
| [Remove a calling plan from a Zoom Room](/docs/api/rest/reference/phone/methods/#operation/unassignCallingPlanFromRoom) | `phone:delete:room_calling_plan:admin` |
| [Remove a calling plan from a Zoom Room](/docs/api/rest/reference/phone/ma/#operation/unassignCallingPlanFromRoom) | `phone:delete:room_calling_plan:master` |
| [List Zoom Rooms without Zoom Phone assignment](/docs/api/rest/reference/phone/methods/#operation/listUnassignedZoomRooms) | `phone:read:list_rooms:admin` |
| [List Zoom Rooms without Zoom Phone assignment](/docs/api/rest/reference/phone/ma/#operation/listUnassignedZoomRooms) | `phone:read:list_rooms:master` |
| [Remove a Zoom Room from a ZP account](/docs/api/rest/reference/phone/methods/#operation/RemoveZoomRoom) | `phone:delete:room:admin` |
| [Remove a Zoom Room from a ZP account](/docs/api/rest/reference/phone/ma/#operation/RemoveZoomRoom) | `phone:delete:room:master` |
| [Get a Zoom Room under Zoom Phone license](/docs/api/rest/reference/phone/methods/#operation/getZoomRoom) | `phone:read:room:admin` |
| [Get a Zoom Room under Zoom Phone license](/docs/api/rest/reference/phone/ma/#operation/getZoomRoom) | `phone:read:room:master` |
| [List Zoom Rooms under Zoom Phone license](/docs/api/rest/reference/phone/methods/#operation/listZoomRooms) | `phone:read:list_rooms:admin` |
| [List Zoom Rooms under Zoom Phone license](/docs/api/rest/reference/phone/ma/#operation/listZoomRooms) | `phone:read:list_rooms:master` |
