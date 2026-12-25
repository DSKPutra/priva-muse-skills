# Zoom Phone API endpoints — Outbound Calling to Settings

99 endpoint rows, grouped by tag in alphabetical order. For the canonical OpenAPI source, base URL, authentication, and scope guidance, see [phone.md](phone.md).

## Endpoints by Tag

### Outbound Calling

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/common_areas/{commonAreaId}/outbound_calling/countries_regions` | Get common area level outbound calling countries and regions | `GetCommonAreaOutboundCallingCountriesAndRegions` |
| PATCH | `/phone/common_areas/{commonAreaId}/outbound_calling/countries_regions` | Update common area level outbound calling countries or regions | `UpdateCommonAreaOutboundCallingCountriesOrRegions` |
| GET | `/phone/common_areas/{commonAreaId}/outbound_calling/exception_rules` | List common area level outbound calling exception rules | `listCommonAreaOutboundCallingExceptionRule` |
| POST | `/phone/common_areas/{commonAreaId}/outbound_calling/exception_rules` | Add common area level outbound calling exception rule | `AddCommonAreaOutboundCallingExceptionRule` |
| DELETE | `/phone/common_areas/{commonAreaId}/outbound_calling/exception_rules/{exceptionRuleId}` | Delete common area level outbound calling exception rule | `deleteCommonAreaOutboundCallingExceptionRule` |
| PATCH | `/phone/common_areas/{commonAreaId}/outbound_calling/exception_rules/{exceptionRuleId}` | Update common area level outbound calling exception rule | `UpdateCommonAreaOutboundCallingExceptionRule` |
| GET | `/phone/outbound_calling/countries_regions` | Get account level outbound calling countries and regions | `GetAccountOutboundCallingCountriesAndRegions` |
| PATCH | `/phone/outbound_calling/countries_regions` | Update account level outbound calling countries or regions | `UpdateAccountOutboundCallingCountriesOrRegions` |
| GET | `/phone/outbound_calling/exception_rules` | List account level outbound calling exception rules | `listAccountOutboundCallingExceptionRule` |
| POST | `/phone/outbound_calling/exception_rules` | Add account level outbound calling exception rule | `AddAccountOutboundCallingExceptionRule` |
| DELETE | `/phone/outbound_calling/exception_rules/{exceptionRuleId}` | Delete account level outbound calling exception rule | `deleteAccountOutboundCallingExceptionRule` |
| PATCH | `/phone/outbound_calling/exception_rules/{exceptionRuleId}` | Update account level outbound calling exception rule | `UpdateAccountOutboundCallingExceptionRule` |
| GET | `/phone/sites/{siteId}/outbound_calling/countries_regions` | Get site level outbound calling countries and regions | `GetSiteOutboundCallingCountriesAndRegions` |
| PATCH | `/phone/sites/{siteId}/outbound_calling/countries_regions` | Update site level outbound calling countries or regions | `UpdateSiteOutboundCallingCountriesOrRegions` |
| GET | `/phone/sites/{siteId}/outbound_calling/exception_rules` | List site level outbound calling exception rules | `listSiteOutboundCallingExceptionRule` |
| POST | `/phone/sites/{siteId}/outbound_calling/exception_rules` | Add site level outbound calling exception rule | `AddSiteOutboundCallingExceptionRule` |
| DELETE | `/phone/sites/{siteId}/outbound_calling/exception_rules/{exceptionRuleId}` | Delete site level outbound calling exception rule | `deleteSiteOutboundCallingExceptionRule` |
| PATCH | `/phone/sites/{siteId}/outbound_calling/exception_rules/{exceptionRuleId}` | Update site level outbound calling exception rule | `UpdateSiteOutboundCallingExceptionRule` |
| GET | `/phone/users/{userId}/outbound_calling/countries_regions` | Get user level outbound calling countries and regions | `GetUserOutboundCallingCountriesAndRegions` |
| PATCH | `/phone/users/{userId}/outbound_calling/countries_regions` | Update user level outbound calling countries or regions | `UpdateUserOutboundCallingCountriesOrRegions` |
| GET | `/phone/users/{userId}/outbound_calling/exception_rules` | List user level outbound calling exception rules | `listUserOutboundCallingExceptionRule` |
| POST | `/phone/users/{userId}/outbound_calling/exception_rules` | Add user level outbound calling exception rule | `AddUserOutboundCallingExceptionRule` |
| DELETE | `/phone/users/{userId}/outbound_calling/exception_rules/{exceptionRuleId}` | Delete user level outbound calling exception rule | `deleteUserOutboundCallingExceptionRule` |
| PATCH | `/phone/users/{userId}/outbound_calling/exception_rules/{exceptionRuleId}` | Update user level outbound calling exception rule | `UpdateUserOutboundCallingExceptionRule` |

### Phone Devices

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/devices` | List devices | `listPhoneDevices` |
| POST | `/phone/devices` | Add a device | `addPhoneDevice` |
| POST | `/phone/devices/sync` | Sync deskphones | `syncPhoneDevice` |
| DELETE | `/phone/devices/{deviceId}` | Delete a device | `deleteADevice` |
| GET | `/phone/devices/{deviceId}` | Get device details | `getADevice` |
| PATCH | `/phone/devices/{deviceId}` | Update a device | `updateADevice` |
| POST | `/phone/devices/{deviceId}/extensions` | Assign an entity to a device | `addExtensionsToADevice` |
| DELETE | `/phone/devices/{deviceId}/extensions/{extensionId}` | Unassign an entity from the device | `deleteExtensionFromADevice` |
| PUT | `/phone/devices/{deviceId}/provision_templates` | Update provision template of a device | `updateProvisionTemplateToDevice` |
| POST | `/phone/devices/{deviceId}/reboot` | Reboot a desk phone | `rebootPhoneDevice` |
| GET | `/phone/smartphones` | List Smartphones | `ListSmartphones` |

### Phone Numbers

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| POST | `/phone/byoc_numbers` | Add BYOC phone numbers | `addBYOCNumber` |
| DELETE | `/phone/numbers` | Delete unassigned phone numbers | `deleteUnassignedPhoneNumbers` |
| GET | `/phone/numbers` | List phone numbers | `listAccountPhoneNumbers` |
| PATCH | `/phone/numbers/sites/{siteId}` | Update a site's unassigned phone numbers | `updateSiteForUnassignedPhoneNumbers` |
| GET | `/phone/numbers/{phoneNumberId}` | Get a phone number | `getPhoneNumberDetails` |
| PATCH | `/phone/numbers/{phoneNumberId}` | Update a phone number | `updatePhoneNumberDetails` |
| POST | `/phone/users/{userId}/phone_numbers` | Assign a phone number to a user | `assignPhoneNumber` |
| DELETE | `/phone/users/{userId}/phone_numbers/{phoneNumberId}` | Unassign a phone number | `UnassignPhoneNumber` |

### Phone Plans

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/calling_plans` | List calling plans | `listCallingPlans` |
| GET | `/phone/plans` | List plan information | `listPhonePlans` |

### Phone Roles

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/roles` | List phone roles | `ListPhoneRoles` |
| POST | `/phone/roles` | Duplicate a phone role | `DuplicatePhoneRole` |
| DELETE | `/phone/roles/{roleId}` | Delete a phone role | `DeletePhoneRole` |
| GET | `/phone/roles/{roleId}` | Get role information | `getRoleInformation` |
| PATCH | `/phone/roles/{roleId}` | Update a phone role | `UpdatePhoneRole` |
| DELETE | `/phone/roles/{roleId}/members` | Delete members in a role | `DelRoleMembers` |
| GET | `/phone/roles/{roleId}/members` | List members in a role | `ListRoleMembers` |
| POST | `/phone/roles/{roleId}/members` | Add members to roles | `AddRoleMembers` |
| DELETE | `/phone/roles/{roleId}/targets` | Delete phone role targets | `DeletePhoneRoleTargets` |
| GET | `/phone/roles/{roleId}/targets` | List phone role targets | `ListPhoneRoleTargets` |
| POST | `/phone/roles/{roleId}/targets` | Add phone role targets | `AddPhoneRoleTargets` |

### Private Directory

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/private_directory/members` | List private directory members | `listPrivateDirectoryMembers` |
| POST | `/phone/private_directory/members` | Add members to a private directory | `addMembersToAPrivateDirectory` |
| DELETE | `/phone/private_directory/members/{extensionId}` | Remove a member from a private directory | `removeAMemberFromAPrivateDirectory` |
| PATCH | `/phone/private_directory/members/{extensionId}` | Update a private directory member | `updateAPrivateDirectoryMember` |

### Provider Exchange

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/carrier_peering/numbers` | List carrier peering phone numbers. | `listCarrierPeeringPhoneNumbers` |
| DELETE | `/phone/peering/numbers` | Remove peering phone numbers | `deletePeeringPhoneNumbers` |
| GET | `/phone/peering/numbers` | List peering phone numbers | `listPeeringPhoneNumbers` |
| PATCH | `/phone/peering/numbers` | Update peering phone numbers | `updatePeeringPhoneNumbers` |
| POST | `/phone/peering/numbers` | Add peering phone numbers | `addPeeringPhoneNumbers` |

### Provision Templates

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/provision_templates` | List provision templates | `listAccountProvisionTemplate` |
| POST | `/phone/provision_templates` | Add a provision template | `addProvisionTemplate` |
| DELETE | `/phone/provision_templates/{templateId}` | Delete a provision template | `deleteProvisionTemplate` |
| GET | `/phone/provision_templates/{templateId}` | Get a provision template | `GetProvisionTemplate` |
| PATCH | `/phone/provision_templates/{templateId}` | Update a provision template | `updateProvisionTemplate` |

### Recordings

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/call_logs/{id}/recordings` | Get recording by call ID | `getPhoneRecordingsByCallIdOrCallLogId` |
| GET | `/phone/recording/download/{fileId}` | Download a phone recording | `phoneDownloadRecordingFile` |
| GET | `/phone/recording_transcript/download/{recordingId}` | Download a phone recording transcript | `phoneDownloadRecordingTranscript` |
| GET | `/phone/recordings` | Get call recordings | `getPhoneRecordings` |
| DELETE | `/phone/recordings/{recordingId}` | Delete a call recording | `deleteCallRecording` |
| PATCH | `/phone/recordings/{recordingId}` | Update auto delete field | `UpdateAutoDeleteField` |
| PUT | `/phone/recordings/{recordingId}/status` | Update Recording Status | `UpdateRecordingStatus` |
| GET | `/phone/users/{userId}/recordings` | Get user's recordings | `phoneUserRecordings` |

### Reports

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/reports/call_charges` | Get call charges usage report | `GetCallChargesUsageReport` |
| GET | `/phone/reports/fax_charges` | Get fax charges usage report | `Getfaxchargesusagereport` |
| GET | `/phone/reports/operationlogs` | Get operation logs report | `getPSOperationLogs` |
| GET | `/phone/reports/sms_charges` | Get SMS/MMS charges usage report | `GetSMSChargesUsageReport` |

### Routing Rules

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/routing_rules` | List directory backup routing rules | `listRoutingRule` |
| POST | `/phone/routing_rules` | Add directory backup routing rule | `addRoutingRule` |
| DELETE | `/phone/routing_rules/{routingRuleId}` | Delete directory backup routing rule | `deleteRoutingRule` |
| GET | `/phone/routing_rules/{routingRuleId}` | Get directory backup routing rule | `getRoutingRule` |
| PATCH | `/phone/routing_rules/{routingRuleId}` | Update directory backup routing rule | `updateRoutingRule` |

### Setting Templates

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/setting_templates` | List setting templates | `listSettingTemplates` |
| POST | `/phone/setting_templates` | Add a setting template | `addSettingTemplate` |
| GET | `/phone/setting_templates/{templateId}` | Get setting template details | `getSettingTemplate` |
| PATCH | `/phone/setting_templates/{templateId}` | Update a setting template | `updateSettingTemplate` |

### Settings

| Method | Endpoint | Summary | Operation ID |
|--------|----------|---------|-------------|
| GET | `/phone/policies/{policyType}` | Get account policy details | `GetAccountPolicyDetails` |
| PATCH | `/phone/policies/{policyType}` | Update account policy | `updateAccountPolicy` |
| GET | `/phone/ported_numbers/orders` | List ported numbers | `listPortedNumbers` |
| GET | `/phone/ported_numbers/orders/{orderId}` | Get ported numbers details | `getPortedNumbersDetails` |
| GET | `/phone/settings` | Get phone account settings | `phoneSetting` |
| PATCH | `/phone/settings` | Update phone account settings | `updatePhoneSettings` |
| GET | `/phone/sip_groups` | List SIP groups | `listSipGroups` |
| GET | `/phone/sip_trunk/trunks` | List BYOC SIP trunks | `listBYOCSIPTrunk` |
