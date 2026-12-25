# Granular OAuth Scopes — Zoom Account, Zoom Auto Dialer, Zoom Billing

Endpoint-to-scope rows captured from https://developers.zoom.us/docs/integrations/oauth-scopes-granular/ . Index, scope format, and captured-data caveats: `../granular-scopes.md`.

## Zoom Account

### Accounts

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Upload virtual background files](/docs/api/rest/reference/account/methods/#operation/uploadVB) | `account:write:virtual_background_files:master`, `account:write:virtual_background_files:admin` |
| [Upload virtual background files](/docs/api/rest/reference/account/ma/#operation/uploadVB) | `account:write:virtual_background_files:master` |
| [Update an account's webinar registration settings](/docs/api/rest/reference/account/methods/#operation/accountSettingsRegistrationUpdate) | `account:update:registration_settings:master` |
| [Update an account's webinar registration settings](/docs/api/rest/reference/account/ma/#operation/accountSettingsRegistrationUpdate) | `account:update:registration_settings:master` |
| [Get sub account details](/docs/api/rest/reference/account/ma/#operation/GetSubAccountDetails) | `account:read:sub_account:master`, `account:read:sub_account:admin` |
| [Delete virtual background files](/docs/api/rest/reference/account/methods/#operation/delVB) | `account:delete:virtual_background_files:master`, `account:delete:virtual_background_files:admin` |
| [Delete virtual background files](/docs/api/rest/reference/account/ma/#operation/delVB) | `account:delete:virtual_background_files:master` |
| [List sub accounts](/docs/api/rest/reference/account/ma/#operation/accounts) | `account:read:list_sub_accounts:master` |
| [Get account settings](/docs/api/rest/reference/account/methods/#operation/accountSettings) | `account:read:settings:admin`, `account:read:settings:master` |
| [Get account settings](/docs/api/rest/reference/account/ma/#operation/accountSettings) | `account:read:settings:master` |
| [Update account settings](/docs/api/rest/reference/account/methods/#operation/accountSettingsUpdate) | `account:update:settings:admin`, `account:update:settings:master` |
| [Update account settings](/docs/api/rest/reference/account/ma/#operation/accountSettingsUpdate) | `account:update:settings:master` |
| [Get an account's webinar registration settings](/docs/api/rest/reference/account/methods/#operation/accountSettingsRegistration) | `account:read:registration_settings:master` |
| [Get an account's webinar registration settings](/docs/api/rest/reference/account/ma/#operation/accountSettingsRegistration) | `account:read:registration_settings:master` |
| [Create a sub account](/docs/api/rest/reference/account/ma/#operation/accountCreate) | `account:write:sub_account:master` |
| [Update the account owner](/docs/api/rest/reference/account/methods/#operation/UpdateTheAccountOwner) | `account:update:owner:master`, `account:update:owner:admin` |
| [Update the account owner](/docs/api/rest/reference/account/ma/#operation/UpdateTheAccountOwner) | `account:update:owner:master` |
| [Update options](/docs/api/rest/reference/account/ma/#operation/UpdateOptions) | `account:update:options:master` |
| [Get account's managed domains](/docs/api/rest/reference/account/methods/#operation/accountManagedDomain) | `account:read:managed_domains:master` |
| [Get account's managed domains](/docs/api/rest/reference/account/ma/#operation/accountManagedDomain) | `account:read:managed_domains:master` |
| [Get account's trusted domains](/docs/api/rest/reference/account/methods/#operation/accountTrustedDomain) | `account:read:trusted_domains:master` |
| [Get account's trusted domains](/docs/api/rest/reference/account/ma/#operation/accountTrustedDomain) | `account:read:trusted_domains:master` |
| [Disassociate a sub account](/docs/api/rest/reference/account/ma/#operation/DisassociateASubAccount) | `account:delete:sub_account:master` |
| [Update locked settings](/docs/api/rest/reference/account/methods/#operation/UpdateLockedSettings) | `account:update:lock_settings:master`, `account:update:lock_settings:admin` |
| [Update locked settings](/docs/api/rest/reference/account/ma/#operation/UpdateLockedSettings) | `account:update:lock_settings:master` |
| [Get locked settings](/docs/api/rest/reference/account/methods/#operation/getAccountLockSettings) | `account:read:lock_settings:master` |
| [Get locked settings](/docs/api/rest/reference/account/ma/#operation/getAccountLockSettings) | `account:read:lock_settings:master` |

### Dashboards

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get top 25 issues of Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRoomIssue) | `dashboard:read:issues_zoomroom:admin` |
| [Get top 25 issues of Zoom Rooms](/docs/api/rest/reference/account/ma/#operation/dashboardZoomRoomIssue) | `dashboard:read:issues_zoomroom:master` |
| [List client meeting satisfaction](/docs/api/rest/reference/account/methods/#operation/listMeetingSatisfaction) | `dashboard:read:meeting_survey:admin` |
| [List client meeting satisfaction](/docs/api/rest/reference/account/ma/#operation/listMeetingSatisfaction) | `dashboard:read:meeting_survey:master` |
| [Get webinar participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantQOS) | `dashboard:read:webinar_participant_qos:admin` |
| [Get webinar participant QoS](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarParticipantQOS) | `dashboard:read:webinar_participant_qos:master` |
| [Get issues of Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardIssueDetailZoomRoom) | `dashboard:read:issues_zoomroom:admin` |
| [Get issues of Zoom Rooms](/docs/api/rest/reference/account/ma/#operation/dashboardIssueDetailZoomRoom) | `dashboard:read:issues_zoomroom:master` |
| [Get zoom meetings client feedback](/docs/api/rest/reference/account/methods/#operation/dashboardClientFeedbackDetail) | `dashboard:read:meeting_feedback:admin` |
| [Get zoom meetings client feedback](/docs/api/rest/reference/account/ma/#operation/dashboardClientFeedbackDetail) | `dashboard:read:meeting_feedback:master` |
| [Get post webinar feedback](/docs/api/rest/reference/account/methods/#operation/participantWebinarFeedback) | `dashboard:read:post_webinar_feedback:admin` |
| [Get post webinar feedback](/docs/api/rest/reference/account/ma/#operation/participantWebinarFeedback) | `dashboard:read:post_webinar_feedback:master` |
| [Get post meeting feedback](/docs/api/rest/reference/account/methods/#operation/participantFeedback) | `dashboard:read:post_meeting_feedback:admin` |
| [Get post meeting feedback](/docs/api/rest/reference/account/ma/#operation/participantFeedback) | `dashboard:read:post_meeting_feedback:master` |
| [List meetings](/docs/api/rest/reference/account/methods/#operation/dashboardMeetings) | `dashboard:read:list_meetings:admin` |
| [List meetings](/docs/api/rest/reference/account/ma/#operation/dashboardMeetings) | `dashboard:read:list_meetings:master` |
| [Get Zoom Rooms details](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRoom) | `dashboard:read:zoomroom:admin` |
| [Get Zoom Rooms details](/docs/api/rest/reference/account/ma/#operation/dashboardZoomRoom) | `dashboard:read:zoomroom:master` |
| [Get webinar participants](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipants) | `dashboard:read:list_webinar_participants:admin` |
| [Get webinar participants](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarParticipants) | `dashboard:read:list_webinar_participants:master` |
| [Get top 25 Zoom Rooms with issues](/docs/api/rest/reference/account/methods/#operation/dashboardIssueZoomRoom) | `dashboard:read:list_zoomrooms:admin` |
| [Get top 25 Zoom Rooms with issues](/docs/api/rest/reference/account/ma/#operation/dashboardIssueZoomRoom) | `dashboard:read:list_zoomrooms:master` |
| [List Zoom Rooms](/docs/api/rest/reference/account/methods/#operation/dashboardZoomRooms) | `dashboard:read:list_zoomrooms:admin` |
| [List Zoom Rooms](/docs/api/rest/reference/account/ma/#operation/dashboardZoomRooms) | `dashboard:read:list_zoomrooms:master` |
| [Get webinar details](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarDetail) | `dashboard:read:webinar:admin` |
| [Get webinar details](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarDetail) | `dashboard:read:webinar:master` |
| [List webinars](/docs/api/rest/reference/account/methods/#operation/dashboardWebinars) | `dashboard:read:list_webinars:admin` |
| [List webinars](/docs/api/rest/reference/account/ma/#operation/dashboardWebinars) | `dashboard:read:list_webinars:master` |
| [List Zoom meetings client feedback](/docs/api/rest/reference/account/methods/#operation/dashboardClientFeedback) | `dashboard:read:list_meetings_feedback:admin` |
| [List Zoom meetings client feedback](/docs/api/rest/reference/account/ma/#operation/dashboardClientFeedback) | `dashboard:read:list_meetings_feedback:master` |
| [Get meeting quality scores](/docs/api/rest/reference/account/methods/#operation/dashboardQuality) | `dashboard:read:meeting_quality_score:admin` |
| [Get meeting quality scores](/docs/api/rest/reference/account/ma/#operation/dashboardQuality) | `dashboard:read:meeting_quality_score:master` |
| [List webinar participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantsQOS) | `dashboard:read:list_webinar_participants_qos:admin` |
| [List webinar participant QoS](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarParticipantsQOS) | `dashboard:read:list_webinar_participants_qos:master` |
| [List meeting participants QoS](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantsQOS) | `dashboard:read:list_meeting_participants_qos:admin` |
| [List meeting participants QoS](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingParticipantsQOS) | `dashboard:read:list_meeting_participants_qos:master` |
| [Get CRC port usage](/docs/api/rest/reference/account/methods/#operation/dashboardCRC) | `dashboard:read:crc_port_usage:admin` |
| [Get CRC port usage](/docs/api/rest/reference/account/ma/#operation/dashboardCRC) | `dashboard:read:crc_port_usage:master` |
| [List the client versions](/docs/api/rest/reference/account/methods/#operation/getClientVersions) | `dashboard:read:client_versions:admin` |
| [List the client versions](/docs/api/rest/reference/account/ma/#operation/getClientVersions) | `dashboard:read:client_versions:master` |
| [Get webinar sharing/recording details](/docs/api/rest/reference/account/methods/#operation/dashboardWebinarParticipantShare) | `dashboard:read:webinar_sharing:admin` |
| [Get webinar sharing/recording details](/docs/api/rest/reference/account/ma/#operation/dashboardWebinarParticipantShare) | `dashboard:read:webinar_sharing:master` |
| [List meeting participants](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipants) | `dashboard:read:list_meeting_participants:admin` |
| [List meeting participants](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingParticipants) | `dashboard:read:list_meeting_participants:master` |
| [Get chat metrics](/docs/api/rest/reference/account/methods/#operation/dashboardChat) | `dashboard:read:chat:admin` |
| [Get chat metrics](/docs/api/rest/reference/account/ma/#operation/dashboardChat) | `dashboard:read:chat:master` |
| [Get meeting sharing/recording details](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantShare) | `dashboard:read:meeting_sharing:admin` |
| [Get meeting sharing/recording details](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingParticipantShare) | `dashboard:read:meeting_sharing:master` |
| [Get meeting participant QoS](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingParticipantQOS) | `dashboard:read:meeting_participant_qos:admin` |
| [Get meeting participant QoS](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingParticipantQOS) | `dashboard:read:meeting_participant_qos:master` |
| [Get meeting details](/docs/api/rest/reference/account/methods/#operation/dashboardMeetingDetail) | `dashboard:read:meeting:admin` |
| [Get meeting details](/docs/api/rest/reference/account/ma/#operation/dashboardMeetingDetail) | `dashboard:read:meeting:master` |

### Data Requests

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get download link for data access request file](/docs/api/rest/reference/account/methods/#operation/DownloadfilesfromDataRequest) | `data_request:read:download:admin` |
| [Cancel data deletion request](/docs/api/rest/reference/account/methods/#operation/CancelDataRequest) | `data_request:delete:request:admin` |
| [List downloadable files for export data request](/docs/api/rest/reference/account/methods/#operation/GetDownloadableFilesforDataRequest) | `data_request:read:download:admin` |
| [List data request history](/docs/api/rest/reference/account/methods/#operation/GetDataRequestsHistory) | `data_request:read:history:admin` |
| [Create data (export/deletion) request](/docs/api/rest/reference/account/methods/#operation/CreateDataAccessRequest) | `data_request:write:request:admin` |

### Information Barriers

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Remove an Information Barrier policy](/docs/api/rest/reference/account/methods/#operation/InformationBarriersDelete) | `information_barrier:delete:policy:admin` |
| [Remove an Information Barrier policy](/docs/api/rest/reference/account/ma/#operation/InformationBarriersDelete) | `information_barrier:delete:policy:master` |
| [Update an Information Barriers policy](/docs/api/rest/reference/account/methods/#operation/InformationBarriersUpdate) | `information_barrier:update:policy:admin` |
| [Update an Information Barriers policy](/docs/api/rest/reference/account/ma/#operation/InformationBarriersUpdate) | `information_barrier:update:policy:master` |
| [Get an Information Barrier policy by ID](/docs/api/rest/reference/account/methods/#operation/InformationBarriersGet) | `information_barrier:read:policy:admin` |
| [Get an Information Barrier policy by ID](/docs/api/rest/reference/account/ma/#operation/InformationBarriersGet) | `information_barrier:read:policy:master` |
| [List information Barrier policies](/docs/api/rest/reference/account/methods/#operation/InformationBarriersList) | `information_barrier:read:list_policies:admin` |
| [List information Barrier policies](/docs/api/rest/reference/account/ma/#operation/InformationBarriersList) | `information_barrier:read:list_policies:master` |
| [Create an Information Barrier policy](/docs/api/rest/reference/account/methods/#operation/InformationBarriersCreate) | `information_barrier:write:policy:admin` |
| [Create an Information Barrier policy](/docs/api/rest/reference/account/ma/#operation/InformationBarriersCreate) | `information_barrier:write:policy:master` |

### Roles

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Unassign a role](/docs/api/rest/reference/account/methods/#operation/roleMemberDelete) | `role:delete:member`, `role:delete:member:admin` |
| [Unassign a role](/docs/api/rest/reference/account/ma/#operation/roleMemberDelete) | `role:delete:member:master` |
| [List roles](/docs/api/rest/reference/account/methods/#operation/roles) | `role:read:list_roles`, `role:read:list_roles:admin` |
| [List roles](/docs/api/rest/reference/account/ma/#operation/roles) | `role:read:list_roles:master` |
| [Update role information](/docs/api/rest/reference/account/methods/#operation/updateRole) | `role:update:role`, `role:update:role:admin` |
| [Update role information](/docs/api/rest/reference/account/ma/#operation/updateRole) | `role:update:role:master` |
| [Delete a role](/docs/api/rest/reference/account/methods/#operation/deleteRole) | `role:delete:role`, `role:delete:role:admin` |
| [Delete a role](/docs/api/rest/reference/account/ma/#operation/deleteRole) | `role:delete:role:master` |
| [Get role information](/docs/api/rest/reference/account/methods/#operation/getRoleInformation) | `role:read:role`, `role:read:role:admin` |
| [Get role information](/docs/api/rest/reference/account/ma/#operation/getRoleInformation) | `role:read:role:master` |
| [List members in a role](/docs/api/rest/reference/account/methods/#operation/roleMembers) | `role:read:list_members`, `role:read:list_members:admin` |
| [List members in a role](/docs/api/rest/reference/account/ma/#operation/roleMembers) | `role:read:list_members:master` |
| [Create a role](/docs/api/rest/reference/account/methods/#operation/createRole) | `role:write:role`, `role:write:role:admin` |
| [Create a role](/docs/api/rest/reference/account/ma/#operation/createRole) | `role:write:role:master` |
| [Assign a role](/docs/api/rest/reference/account/methods/#operation/AddRoleMembers) | `role:write:member`, `role:write:member:admin` |
| [Assign a role](/docs/api/rest/reference/account/ma/#operation/AddRoleMembers) | `role:write:member:master` |

### Survey Management

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Get survey info](/docs/api/rest/reference/account/methods/#operation/getSurveyInfo) | `survey_management:read:survey:admin` |
| [Get survey info](/docs/api/rest/reference/account/ma/#operation/getSurveyInfo) | `survey_management:read:survey:master` |
| [Get survey instances](/docs/api/rest/reference/account/methods/#operation/getSurveyInstancesInfo) | `survey_management:read:list_survey_instances:admin` |
| [Get survey instances](/docs/api/rest/reference/account/ma/#operation/getSurveyInstancesInfo) | `survey_management:read:list_survey_instances:master` |
| [Get survey answers](/docs/api/rest/reference/account/methods/#operation/getSurveyAnswers) | `survey_management:read:list_survey_answers:admin` |
| [Get survey answers](/docs/api/rest/reference/account/ma/#operation/getSurveyAnswers) | `survey_management:read:list_survey_answers:master` |
| [Get surveys](/docs/api/rest/reference/account/methods/#operation/getAccountSurveys) | `survey_management:read:list_surveys:admin` |
| [Get surveys](/docs/api/rest/reference/account/ma/#operation/getAccountSurveys) | `survey_management:read:list_surveys:master` |

## Zoom Auto Dialer

### Prospect Management

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Next OAuth error messages](/docs/integrations/oauth-error-messages/) | `zoom_auto_dialer:update:prospects:admin` |

## Zoom Billing

### Billing

| API Endpoint | Granular Scopes |
|--------------|-----------------|
| [Cancel a base plan](/docs/api/rest/reference/billing/ma/#operation/CancelABasePlan) | `billing:update:cancel_plan:master` |
| [Download subaccounts' billing invoice reports](/docs/api/rest/reference/billing/ma/#operation/downloadBillingInvoiceReport) | `billing:read:download_invoice_reports:master` |
| [Download an invoice file](/docs/api/rest/reference/billing/ma/#operation/downloadInvoicePDF) | `billing:read:download_invoice_file:master` |
| [Get account plan information](/docs/api/rest/reference/billing/ma/#operation/GetAccountPlanInformation) | `billing:read:plan_information:master`, `billing:read:plan_information:admin` |
| [Update billing information](/docs/api/rest/reference/billing/ma/#operation/UpdateBillingInformation) | `billing:update:billing_information:master` |
| [List upcoming renewal accounts](/docs/api/rest/reference/billing/ma/#operation/Getupcomingrenewalaccounts) | `billing:read:list_upcoming_renewal_accounts:master` |
| [Update a base plan](/docs/api/rest/reference/billing/ma/#operation/UpdateABasePlan) | `billing:update:plan:master` |
| [Get invoice details](/docs/api/rest/reference/billing/ma/#operation/GetInvoiceDetails) | `billing:read:invoice_details:master`, `billing:read:invoice_details:admin` |
| [Update an account's additional plan](/docs/api/rest/reference/billing/ma/#operation/UpdateAnAccount'sAdditionalPlan) | `billing:update:additional_plans:master` |
| [Get billing information](/docs/api/rest/reference/billing/ma/#operation/GetBillingInformation) | `billing:read:billing_information:master`, `billing:read:billing_information:admin` |
| [List billing invoices](/docs/api/rest/reference/billing/ma/#operation/ListBillingInvoices) | `billing:read:list_invoices:master`, `billing:read:list_invoices:admin` |
| [Get plan usage](/docs/api/rest/reference/billing/ma/#operation/GetPlanUsage) | `billing:read:plan_usage:master`, `billing:read:plan_usage:admin` |
| [Subscribe subaccount to an additional plan](/docs/api/rest/reference/billing/ma/#operation/SubscribeAccountToAnAdditionalPlan) | `billing:write:subscribe_additional_plans:master` |
| [Cancel additional plans](/docs/api/rest/reference/billing/ma/#operation/CancelAdditionalPlans) | `billing:update:cancel_additional_plans:master` |
| [Download an invoice file (v2)](/docs/api/rest/reference/billing/ma/#operation/downloadInvoicePDFFile) | `billing:read:download_invoice_file:master` |
| [Delete subaccounts' billing invoice report](/docs/api/rest/reference/billing/ma/#operation/deleteBillingInvoiceReport) | `billing:delete:invoice_report:master` |
| [Subscribe an account to a plan](/docs/api/rest/reference/billing/ma/#operation/SubscribeAccountToAPlan) | `billing:write:subscribe_plan:master` |
