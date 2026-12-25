# Classic OAuth Scopes — ContactCenter

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## ContactCenter
### contact_center_asset_library:read:admin

View your contact center asset library information

**Associated APIs:**

- [List assets](/docs/api/rest/reference/contact-center/methods/#operation/listAssets)
- [List asset categories](/docs/api/rest/reference/contact-center/methods/#operation/listAssetCategories)
- [Get an asset](/docs/api/rest/reference/contact-center/methods/#operation/getAnAsset)
- [Get an asset category](/docs/api/rest/reference/contact-center/methods/#operation/getAnAssetCategory)

### contact_center_asset_library:write:admin

Manage your contact center asset library information

**Associated APIs:**

- [Create an asset](/docs/api/rest/reference/contact-center/methods/#operation/createAnAsset)
- [Delete an asset](/docs/api/rest/reference/contact-center/methods/#operation/deleteAnAsset)
- [Update an asset](/docs/api/rest/reference/contact-center/methods/#operation/updateAnAsset)
- [Delete an asset category](/docs/api/rest/reference/contact-center/methods/#operation/deleteAnAssetCategory)
- [Create an asset category](/docs/api/rest/reference/contact-center/methods/#operation/createAnAssetCategory)
- [Update an asset category](/docs/api/rest/reference/contact-center/methods/#operation/updateAnAssetCategory)
- [Delete asset items](/docs/api/rest/reference/contact-center/methods/#operation/Deleteassetitems)
- [Duplicate an asset](/docs/api/rest/reference/contact-center/methods/#operation/duplicateAnAsset)

### contact_center_contact:read:admin

View address book information

**Associated APIs:**

- [List address books](/docs/api/rest/reference/contact-center/methods/#operation/listAddressBooks)
- [Get an address book unit](/docs/api/rest/reference/contact-center/methods/#operation/getUnit)
- [List address book units](/docs/api/rest/reference/contact-center/methods/#operation/listUnits)
- [List a contact's custom fields](/docs/api/rest/reference/contact-center/methods/#operation/ListContactCustomFields)
- [List an address book's custom fields](/docs/api/rest/reference/contact-center/methods/#operation/Listaddressbookcustomfields)
- [Get an address book](/docs/api/rest/reference/contact-center/methods/#operation/getAddressBook)
- [Get an address book contact](/docs/api/rest/reference/contact-center/methods/#operation/getContact)
- [List address book contacts](/docs/api/rest/reference/contact-center/methods/#operation/listContacts)
- [Get an address book's custom field](/docs/api/rest/reference/contact-center/methods/#operation/Getaaddressbookcustomfield)

### contact_center_contact:write:admin

Update address book information

**Associated APIs:**

- [Update an address book unit](/docs/api/rest/reference/contact-center/methods/#operation/updateUnit)
- [Update an address book contact](/docs/api/rest/reference/contact-center/methods/#operation/updateContact)
- [Update an address book custom field](/docs/api/rest/reference/contact-center/methods/#operation/Updateacustomfield)
- [Create an address book contact](/docs/api/rest/reference/contact-center/methods/#operation/createContact)
- [Create an address book unit](/docs/api/rest/reference/contact-center/methods/#operation/createUnit)
- [Create an address book custom field](/docs/api/rest/reference/contact-center/methods/#operation/Createacustomfield)
- [Delete an address book contact](/docs/api/rest/reference/contact-center/methods/#operation/contactDelete)
- [Delete an address book custom field](/docs/api/rest/reference/contact-center/methods/#operation/Deleteancustomfield)
- [Delete an address book unit](/docs/api/rest/reference/contact-center/methods/#operation/deleteUnit)
- [Delete an address book](/docs/api/rest/reference/contact-center/methods/#operation/deleteAddressBook)
- [Create an address book](/docs/api/rest/reference/contact-center/methods/#operation/createAddressBook)
- [Update an address book](/docs/api/rest/reference/contact-center/methods/#operation/updateAddressBook)

### contact_center_disposition:read:admin

View your contact center disposition information

**Associated APIs:**

- [Get a disposition set](/docs/api/rest/reference/contact-center/methods/#operation/getSet)
- [List disposition sets](/docs/api/rest/reference/contact-center/methods/#operation/listSets)
- [Get a disposition](/docs/api/rest/reference/contact-center/methods/#operation/getDisposition)
- [List dispositions](/docs/api/rest/reference/contact-center/methods/#operation/listDispositions)

### contact_center_disposition:write:admin

Manage your contact center disposition information

**Associated APIs:**

- [Create a disposition set](/docs/api/rest/reference/contact-center/methods/#operation/createSet)
- [Delete a disposition](/docs/api/rest/reference/contact-center/methods/#operation/deleteDisposition)
- [Update a disposition](/docs/api/rest/reference/contact-center/methods/#operation/updateDisposition)
- [Delete a disposition set](/docs/api/rest/reference/contact-center/methods/#operation/deleteSet)
- [Update a disposition set](/docs/api/rest/reference/contact-center/methods/#operation/updateSet)
- [Create a disposition](/docs/api/rest/reference/contact-center/methods/#operation/createDisposition)

### contact_center_engagement:read:admin

View all contact center engagement information

**Associated APIs:**

- [Poll an engagement recording's status](/docs/api/rest/reference/contact-center/methods/#operation/EngagementRecordingStatus)
- [Get an engagement's survey](/docs/api/rest/reference/contact-center/methods/#operation/getEngagementSurvey)

### contact_center_engagement:write:admin

Manage all contact center engagement information

**Associated APIs:**

- [Control an engagement's recording](/docs/api/rest/reference/contact-center/methods/#operation/engagementRecordingControl)
- [Update an engagement](/docs/api/rest/reference/contact-center/methods/#operation/updateEngagement)
- [Start an engagement](/docs/api/rest/reference/contact-center/methods/#operation/Startworkitemengagement)

### contact_center_flow:read:admin

View all contact center flow information

**Associated APIs:**

- [List the closures' flows](/docs/api/rest/reference/contact-center/methods/#operation/listClosureSetFlows)
- [List flows](/docs/api/rest/reference/contact-center/methods/#operation/listFlows)
- [Export a flow](/docs/api/rest/reference/contact-center/methods/#operation/ExportFlow)
- [List entry points](/docs/api/rest/reference/contact-center/methods/#operation/ListentryPoints)
- [List flow's entry points](/docs/api/rest/reference/contact-center/methods/#operation/ListFlowEntryPoints)
- [Get a flow](/docs/api/rest/reference/contact-center/methods/#operation/getAFlow)
- [List the business hours' flows](/docs/api/rest/reference/contact-center/methods/#operation/listBusinessHourFlows)

### contact_center_inbox:read:admin

View all contact center inbox information

**Associated APIs:**

- [List an inbox's messages](/docs/api/rest/reference/contact-center/methods/#operation/listInboxMessages)
- [Get an inbox](/docs/api/rest/reference/contact-center/methods/#operation/getInbox)
- [List inboxes](/docs/api/rest/reference/contact-center/methods/#operation/listInbox)
- [Get inbox email notification list](/docs/api/rest/reference/contact-center/methods/#operation/Getinboxemailnotificationlist)
- [List an account's inbox messages](/docs/api/rest/reference/contact-center/methods/#operation/listInboxesMessages)

### contact_center_inbox:write:admin

Manage all contact center inbox information

**Associated APIs:**

- [Update an inbox](/docs/api/rest/reference/contact-center/methods/#operation/inboxUpdate)
- [Delete an inbox's messages](/docs/api/rest/reference/contact-center/methods/#operation/inboxMessagesDelete)
- [Delete inboxes](/docs/api/rest/reference/contact-center/methods/#operation/inboxesDelete)
- [Update an inbox email notification](/docs/api/rest/reference/contact-center/methods/#operation/Updateaninboxemailnotification)
- [Create an inbox](/docs/api/rest/reference/contact-center/methods/#operation/inboxCreate)
- [Delete inbox messages](/docs/api/rest/reference/contact-center/methods/#operation/inboxesMessagesDelete)
- [Delete an inbox message](/docs/api/rest/reference/contact-center/methods/#operation/inboxMessageDelete)

### contact_center_note:read:admin

View all contact center note information

**Associated APIs:**

- [List notes](/docs/api/rest/reference/contact-center/methods/#operation/notes)
- [Get a note](/docs/api/rest/reference/contact-center/methods/#operation/getNote)
- [List engagement notes](/docs/api/rest/reference/contact-center/methods/#operation/engagementNotes)

### contact_center_note:write

Manage all contact center note information

**Associated APIs:**

- [Update a note](/docs/api/rest/reference/contact-center/methods/#operation/noteUpdate)

### contact_center_operating_hours:read:admin

View all contact center operating hours information

**Associated APIs:**

- [List business hours](/docs/api/rest/reference/contact-center/methods/#operation/listBusinessHours)
- [Get a closure set](/docs/api/rest/reference/contact-center/methods/#operation/getAClosureSet)
- [List closures](/docs/api/rest/reference/contact-center/methods/#operation/listClosures)
- [Get business hours](/docs/api/rest/reference/contact-center/methods/#operation/getABusinessHour)

### contact_center_operating_hours:write:admin

Manage all contact center operating hours information

**Associated APIs:**

- [Create business hours](/docs/api/rest/reference/contact-center/methods/#operation/businessHourCreate)
- [Delete business hours](/docs/api/rest/reference/contact-center/methods/#operation/businessHourDelete)
- [Update business hours](/docs/api/rest/reference/contact-center/methods/#operation/businessHourUpdate)
- [Create a closure set](/docs/api/rest/reference/contact-center/methods/#operation/closuresSetCreate)
- [Delete a closure set](/docs/api/rest/reference/contact-center/methods/#operation/closureSetDelete)
- [Update a closure set](/docs/api/rest/reference/contact-center/methods/#operation/closureSetUpdate)

### contact_center_operation_logs:read:admin

Read permission for Operation logs

**Associated APIs:**

- [List operation logs](/docs/api/rest/reference/contact-center/methods/#operation/listOperationLogs)

### contact_center_outbound_campaign:delete:admin

Delete an Outbound Campaign.

**Associated APIs:**

- [Delete an outbound campaign](/docs/api/rest/reference/contact-center/methods/#operation/deleteOutboundCampaign)

### contact_center_outbound_campaign:read:admin

View an Outbound Campaign.

**Associated APIs:**

- [List outbound campaigns](/docs/api/rest/reference/contact-center/methods/#operation/listOutboundCampaigns)
- [Get an outbound campaign](/docs/api/rest/reference/contact-center/methods/#operation/getOutboundCampaign)

### contact_center_outbound_campaign:update:admin

Update an Outbound Campaign

**Associated APIs:**

- [Update an outbound campaign](/docs/api/rest/reference/contact-center/methods/#operation/updateOutboundCampaign)

### contact_center_outbound_campaign:write:admin

Create an Outbound Campaign

**Associated APIs:**

- [Update an outbound campaign status](/docs/api/rest/reference/contact-center/methods/#operation/Updateanoutboundcampaignstatus)
- [Create an outbound campaign](/docs/api/rest/reference/contact-center/methods/#operation/createOutboundCampaign)

### contact_center_outbound_campaign_contactlist:read:admin

Get campaign contact list

**Associated APIs:**

- [Get a campaign contact list](/docs/api/rest/reference/contact-center/methods/#operation/getCampaignContactList)
- [List campaign contact lists](/docs/api/rest/reference/contact-center/methods/#operation/listCampaignContactLists)

### contact_center_outbound_campaign_contactlist:write:admin

Create campaign contact list

**Associated APIs:**

- [Create a campaign contact list](/docs/api/rest/reference/contact-center/methods/#operation/createCampaignContactList)
- [Update a campaign contact list](/docs/api/rest/reference/contact-center/methods/#operation/updateCampaignContactList)
- [Remove a campaign contact list](/docs/api/rest/reference/contact-center/methods/#operation/deleteCampaignContactList)

### contact_center_outbound_campaign_contacts:read:admin

Get campaign contact list contact

**Associated APIs:**

- [Get a campaign contact list's contact](/docs/api/rest/reference/contact-center/methods/#operation/getCampaignContactListContact)
- [List campaign contact list contacts](/docs/api/rest/reference/contact-center/methods/#operation/listCampaignContactListContacts)

### contact_center_outbound_campaign_contacts:write:admin

Create campaign contact list contact

**Associated APIs:**

- [Create a campaign contact list's contact](/docs/api/rest/reference/contact-center/methods/#operation/createCampaignContactListContact)
- [Update contact on a campaign contact list](/docs/api/rest/reference/contact-center/methods/#operation/updateCampaignContactListContact)
- [Remove campaign contact list's contact](/docs/api/rest/reference/contact-center/methods/#operation/deleteCampaigncontactListContact)

### contact_center_preference:read:admin

View your contact center preference information

**Associated APIs:**

- [List system statuses](/docs/api/rest/reference/contact-center/methods/#operation/listSystemStatus)
- [Get a system status](/docs/api/rest/reference/contact-center/methods/#operation/getAStatus)

### contact_center_preference:write:admin

Manage your contact center preference information

**Associated APIs:**

- [Update a system status](/docs/api/rest/reference/contact-center/methods/#operation/updateSystemStatus)
- [Create a system status](/docs/api/rest/reference/contact-center/methods/#operation/createSystemStatus)
- [Delete a system status](/docs/api/rest/reference/contact-center/methods/#operation/deleteSystemStatus)

### contact_center_queue:read:admin

View your contact center queue information

**Associated APIs:**

- [List a queue's scheduled callbacks availability](/docs/api/rest/reference/contact-center/methods/#operation/Listqueuescheduledcallbacksavailability)
- [List queue templates](/docs/api/rest/reference/contact-center/methods/#operation/Listqueuetemplates)
- [List queue disposition sets](/docs/api/rest/reference/contact-center/methods/#operation/getQueueDispositionSets)
- [Get a closure set](/docs/api/rest/reference/contact-center/methods/#operation/getAClosureSet)
- [List queue supervisors](/docs/api/rest/reference/contact-center/methods/#operation/getQueueSupervisors)
- [List closures](/docs/api/rest/reference/contact-center/methods/#operation/listClosures)
- [List queue dispositions](/docs/api/rest/reference/contact-center/methods/#operation/getQueueDispositions)
- [List business hours](/docs/api/rest/reference/contact-center/methods/#operation/listBusinessHours)
- [List queue agents](/docs/api/rest/reference/contact-center/methods/#operation/getQueueAgents)
- [Get inbox access queues](/docs/api/rest/reference/contact-center/methods/#operation/listInboxQueues)
- [List the business hours' queues](/docs/api/rest/reference/contact-center/methods/#operation/listBusinessHourQueues)
- [Get a queue](/docs/api/rest/reference/contact-center/methods/#operation/getAQueue)
- [List the closures' queues](/docs/api/rest/reference/contact-center/methods/#operation/listClosureSetQueues)
- [Get a queue's operating hours](/docs/api/rest/reference/contact-center/methods/#operation/getAQueueOperatingHours)
- [Get business hours](/docs/api/rest/reference/contact-center/methods/#operation/getABusinessHour)
- [List queues](/docs/api/rest/reference/contact-center/methods/#operation/listQueues)

### contact_center_queue:write:admin

Manage your contact center queue information

**Associated APIs:**

- [Unassign a queue team](/docs/api/rest/reference/contact-center/methods/#operation/deleteQueueTeam)
- [Delete a queue's interrupt menu configuration](/docs/api/rest/reference/contact-center/methods/#operation/deleteQueueInterruptMenu)
- [Unassign multiple teams in a queue](/docs/api/rest/reference/contact-center/methods/#operation/batchDeleteQueueTeams)
- [Assign queue dispositions](/docs/api/rest/reference/contact-center/methods/#operation/assignQueueDispositions)
- [Batch create queues with a template](/docs/api/rest/reference/contact-center/methods/#operation/Batchcreatequeueswithatemplate)
- [Unassign a queue agent](/docs/api/rest/reference/contact-center/methods/#operation/deleteQueueAgent)
- [Update a queue](/docs/api/rest/reference/contact-center/methods/#operation/queueUpdate)
- [Update a queue's operating hours](/docs/api/rest/reference/contact-center/methods/#operation/QueueOperatingHoursUpdate)
- [Create business hours](/docs/api/rest/reference/contact-center/methods/#operation/businessHourCreate)
- [Unassign a queue supervisor](/docs/api/rest/reference/contact-center/methods/#operation/deleteQueueSupervisor)
- [Batch delete queues](/docs/api/rest/reference/contact-center/methods/#operation/Batchdeletequeues)
- [Assign queue teams](/docs/api/rest/reference/contact-center/methods/#operation/assignQueueTeams)
- [Unassign a queue disposition set](/docs/api/rest/reference/contact-center/methods/#operation/deleteQueueDispositionSet)
- [Remove inbox access queues](/docs/api/rest/reference/contact-center/methods/#operation/unassignInboxQueues)
- [Update a queue's interrupt settings](/docs/api/rest/reference/contact-center/methods/#operation/updateQueueInterrupts)
- [Assign inbox access queues](/docs/api/rest/reference/contact-center/methods/#operation/assignInboxQueues)
- [Delete an attendee from a scheduled callback event](/docs/api/rest/reference/contact-center/methods/#operation/Deleteascheduledcallbackforanattendee)
- [Schedule a callback on a queue](/docs/api/rest/reference/contact-center/methods/#operation/Scheduleacallbackonaqueue)
- [Unassign a queue disposition](/docs/api/rest/reference/contact-center/methods/#operation/deleteQueueDisposition)
- [Update a queue agent](/docs/api/rest/reference/contact-center/methods/#operation/updateQueueAgent)
- [Delete a queue](/docs/api/rest/reference/contact-center/methods/#operation/queueDelete)
- [Create a closure set](/docs/api/rest/reference/contact-center/methods/#operation/closuresSetCreate)
- [Create a queue](/docs/api/rest/reference/contact-center/methods/#operation/queueCreate)
- [Assign queue disposition sets](/docs/api/rest/reference/contact-center/methods/#operation/assignQueueDispositionSets)
- [Assign queue agents](/docs/api/rest/reference/contact-center/methods/#operation/assignQueueAgents)
- [Assign a queue menu based interrupt](/docs/api/rest/reference/contact-center/methods/#operation/assignQueueMenuBasedInterrupt)
- [Assign queue supervisors](/docs/api/rest/reference/contact-center/methods/#operation/assignQueueSupervisors)

### contact_center_recording:read

View your contact center recording information.

**Associated APIs:**

- [List queue recordings](/docs/api/rest/reference/contact-center/methods/#operation/listQueueRecordings)
- [List a user's recordings](/docs/api/rest/reference/contact-center/methods/#operation/listUserRecordings)

### contact_center_recording:read:admin

View all contact center recording information

**Associated APIs:**

- [List recordings](/docs/api/rest/reference/contact-center/methods/#operation/listRecordings)
- [List a user's recordings](/docs/api/rest/reference/contact-center/methods/#operation/listUserRecordings)
- [List queue recordings](/docs/api/rest/reference/contact-center/methods/#operation/listQueueRecordings)
- [List engagement recordings](/docs/api/rest/reference/contact-center/methods/#operation/listEngagementRecordings)

### contact_center_recording:write:admin

Manage all contact center recording information

**Associated APIs:**

- [Delete a recording](/docs/api/rest/reference/contact-center/methods/#operation/deleteRecording)
- [Delete engagement recordings](/docs/api/rest/reference/contact-center/methods/#operation/deleteEngagementRecordings)
- [Delete queue recordings](/docs/api/rest/reference/contact-center/methods/#operation/deleteQueueRecordings)
- [Delete a user's recordings](/docs/api/rest/reference/contact-center/methods/#operation/deleteUserRecordings)

### contact_center_region:read:admin

View all contact center region information

**Associated APIs:**

- [Get a region](/docs/api/rest/reference/contact-center/methods/#operation/GetARegion)
- [List regions](/docs/api/rest/reference/contact-center/methods/#operation/ListRegions)
- [List a region's users](/docs/api/rest/reference/contact-center/methods/#operation/ListRegion'sUsers)

### contact_center_region:write:admin

Manage all contact center region information

**Associated APIs:**

- [Delete a region](/docs/api/rest/reference/contact-center/methods/#operation/DeleteARegion)
- [Update a region](/docs/api/rest/reference/contact-center/methods/#operation/UpdateARegion)
- [Create a region](/docs/api/rest/reference/contact-center/methods/#operation/CreateARegion)
- [Assign users to a region](/docs/api/rest/reference/contact-center/methods/#operation/AssignUsersToARegion)

### contact_center_report:read:admin

View all contact center report information

**Associated APIs:**

- [List historical queue's agents reports](/docs/api/rest/reference/contact-center/methods/#operation/listQueueAgentMetric)
- [List agent's status history reports](/docs/api/rest/reference/contact-center/methods/#operation/listAgentStatusHistory)
- [Get an engagement's events](/docs/api/rest/reference/contact-center/methods/#operation/getEngagementEvents)
- [List historical outbound dialer performance dataset data](/docs/api/rest/reference/contact-center/methods/#operation/Listhistoricaloutbounddialerperformancedatasetdata)
- [List historical disposition dataset data](/docs/api/rest/reference/contact-center/methods/#operation/Listhistoricaldispositiondatasetdata)
- [Get an engagement](/docs/api/rest/reference/contact-center/methods/#operation/getEngagement)
- [List historical queue reports](/docs/api/rest/reference/contact-center/methods/#operation/listHistoricalQueueMetric)
- [List historical engagement dataset data](/docs/api/rest/reference/contact-center/methods/#operation/Listengagementdatasetdata)
- [List historical detail reports](/docs/api/rest/reference/contact-center/methods/#operation/listHistoricalDetailMetric)
- [List historical queue performance dataset data](/docs/api/rest/reference/contact-center/methods/#operation/Listhistoricalqueueperformancedatasetdata)
- [List historical flow performance dataset data](/docs/api/rest/reference/contact-center/methods/#operation/Listhistoricalflowperformancedatasetdata)
- [List historical agent timecard dataset data](/docs/api/rest/reference/contact-center/methods/#operation/Listhistoricalagenttimecarddatasetdata)
- [List agent leg reports](/docs/api/rest/reference/contact-center/methods/#operation/listAgentLegMetric)
- [List agent's time sheet reports](/docs/api/rest/reference/contact-center/methods/#operation/listAgentTimeSheet)
- [List historical agent reports by queue](/docs/api/rest/reference/contact-center/methods/#operation/listQueueAgentsMetrics)
- [List engagements](/docs/api/rest/reference/contact-center/methods/#operation/listEngagements)
- [List historical Zoom Phone to Contact Center call journey data](/docs/api/rest/reference/contact-center/methods/#operation/ListhistoricalZoomphonetozcccalljourneydata)
- [List historical engagement log data](/docs/api/rest/reference/contact-center/methods/#operation/Listhistoricalengagementlogs)
- [List historical agent performance dataset data](/docs/api/rest/reference/contact-center/methods/#operation/Listhistoricalagentperformancedatasetdata)

### contact_center_role:read:admin

View your contact center role information

**Associated APIs:**

- [Get a role](/docs/api/rest/reference/contact-center/methods/#operation/getRole)
- [List users of a role](/docs/api/rest/reference/contact-center/methods/#operation/getRoleUsers)
- [List roles](/docs/api/rest/reference/contact-center/methods/#operation/listRoles)

### contact_center_role:write:admin

Manage your contact center role information

**Associated APIs:**

- [Delete a role](/docs/api/rest/reference/contact-center/methods/#operation/deleteRole)
- [Assign a role](/docs/api/rest/reference/contact-center/methods/#operation/assignRoleUsers)
- [Delete role privileges](/docs/api/rest/reference/contact-center/methods/#operation/Deleteroleprivileges)
- [Update a role](/docs/api/rest/reference/contact-center/methods/#operation/updateRole)
- [Create a role](/docs/api/rest/reference/contact-center/methods/#operation/createRole)
- [Unassign a role](/docs/api/rest/reference/contact-center/methods/#operation/deleteRoleUser)
- [Duplicate a role](/docs/api/rest/reference/contact-center/methods/#operation/Duplicatearole)

### contact_center_routing_profile:read:admin

View routing profile information.

**Associated APIs:**

- [Get a consumer routing profile](/docs/api/rest/reference/contact-center/methods/#operation/Getaconsumerroutingprofile)
- [List agent routing profiles](/docs/api/rest/reference/contact-center/methods/#operation/Listagentroutingprofiles)
- [Get an agent routing profile](/docs/api/rest/reference/contact-center/methods/#operation/getAgentRoutingProfile)
- [List consumer routing profiles](/docs/api/rest/reference/contact-center/methods/#operation/Listconsumerroutingprofiles)

### contact_center_skill:read:admin

View all contact center skill information

**Associated APIs:**

- [List user's skills](/docs/api/rest/reference/contact-center/methods/#operation/ListAUserSkills)
- [Get a skill](/docs/api/rest/reference/contact-center/methods/#operation/getSkill)
- [Get a skill category](/docs/api/rest/reference/contact-center/methods/#operation/getSkillCategory)
- [List skills](/docs/api/rest/reference/contact-center/methods/#operation/listSkills)
- [List skill categories](/docs/api/rest/reference/contact-center/methods/#operation/listSkillCategory)

### contact_center_skill:write:admin

Manage all contact center skill information

**Associated APIs:**

- [Update a skill category](/docs/api/rest/reference/contact-center/methods/#operation/SkillCategoryUpdate)
- [Create a skill category](/docs/api/rest/reference/contact-center/methods/#operation/SkillCategoryCreate)
- [Delete a skill category](/docs/api/rest/reference/contact-center/methods/#operation/SkillCategoryDelete)
- [Update a skill](/docs/api/rest/reference/contact-center/methods/#operation/skillNameUpdate)
- [Assign user's skills](/docs/api/rest/reference/contact-center/methods/#operation/assignSkills)
- [Create a skill](/docs/api/rest/reference/contact-center/methods/#operation/skillCreate)
- [Delete a skill](/docs/api/rest/reference/contact-center/methods/#operation/skillDelete)
- [Unassign user's skill](/docs/api/rest/reference/contact-center/methods/#operation/deleteASkill)

### contact_center_sms:master

View sub account’s SMS log information

**Associated APIs:**

- [List SMS logs](/docs/api/rest/reference/contact-center/ma/#operation/listSMS)

### contact_center_sms:read:admin

View all contact center SMS log information

**Associated APIs:**

- [List SMS logs](/docs/api/rest/reference/contact-center/methods/#operation/listSMS)

### contact_center_user:read:admin

View all contact center user’s details

**Associated APIs:**

- [List users of a skill](/docs/api/rest/reference/contact-center/methods/#operation/listSkillUsers)
- [List user's devices](/docs/api/rest/reference/contact-center/methods/#operation/Listuserdevices)
- [List users' profiles](/docs/api/rest/reference/contact-center/methods/#operation/users)
- [Get a user's profile](/docs/api/rest/reference/contact-center/methods/#operation/userGet)
- [List user's queues](/docs/api/rest/reference/contact-center/methods/#operation/listUserQueues)
- [List user templates](/docs/api/rest/reference/contact-center/methods/#operation/ListUserTemplates)
- [Get an inbox's users](/docs/api/rest/reference/contact-center/methods/#operation/listInboxUsers)

### contact_center_user:write:admin

View and manage all contact center user's details

**Associated APIs:**

- [Update a user's profile](/docs/api/rest/reference/contact-center/methods/#operation/userUpdate)
- [Assign inbox access users](/docs/api/rest/reference/contact-center/methods/#operation/assignInboxUsers)
- [Batch update user status](/docs/api/rest/reference/contact-center/methods/#operation/Batchupdateuserstatus)
- [Unassign inbox access users](/docs/api/rest/reference/contact-center/methods/#operation/unassignInboxUsers)
- [Batch delete user profiles](/docs/api/rest/reference/contact-center/methods/#operation/batchDeleteUsers)
- [Create a user's profile](/docs/api/rest/reference/contact-center/methods/#operation/createUser)
- [Batch create user profiles](/docs/api/rest/reference/contact-center/methods/#operation/BatchCreateUsers)
- [Batch update user profiles](/docs/api/rest/reference/contact-center/methods/#operation/BatchUpdateUsers)
- [Update a user's status](/docs/api/rest/reference/contact-center/methods/#operation/Updateauser'sstatus)
- [Delete a user's profile](/docs/api/rest/reference/contact-center/methods/#operation/userDelete)
- [Command control of a user](/docs/api/rest/reference/contact-center/methods/#operation/userControl)

### contact_center_variable:read:admin

View all contact center variable information

**Associated APIs:**

- [Get a variable](/docs/api/rest/reference/contact-center/methods/#operation/variableGet)
- [Get a variable group](/docs/api/rest/reference/contact-center/methods/#operation/getAVariableGroup)
- [List variable groups](/docs/api/rest/reference/contact-center/methods/#operation/listVariableGroups)
- [List variables](/docs/api/rest/reference/contact-center/methods/#operation/variables)

### contact_center_variable:write:admin

Manage all contact center variable information

**Associated APIs:**

- [Create a variable](/docs/api/rest/reference/contact-center/methods/#operation/createVariable)
- [Create a variable group](/docs/api/rest/reference/contact-center/methods/#operation/createVariableGroup)
- [Update a variable](/docs/api/rest/reference/contact-center/methods/#operation/variableUpdate)
- [Update a variable group](/docs/api/rest/reference/contact-center/methods/#operation/updateVariableGroup)
- [Delete a variable](/docs/api/rest/reference/contact-center/methods/#operation/variableDelete)
- [Delete a variable group](/docs/api/rest/reference/contact-center/methods/#operation/DeleteGroup)

### contact_center_variable_log:read:admin

View variable log information

**Associated APIs:**

- [List variable logs](/docs/api/rest/reference/contact-center/methods/#operation/listVariableLogs)
- [Get a variable log](/docs/api/rest/reference/contact-center/methods/#operation/getVariableLog)

### contact_center_variable_log:write:admin

Manage variable log information

**Associated APIs:**

- [Delete a variable log](/docs/api/rest/reference/contact-center/methods/#operation/deleteVariableLog)

### contact_center_voice_call:master

View sub account’s voice call information

**Associated APIs:**

- [List voice call logs](/docs/api/rest/reference/contact-center/ma/#operation/listVoiceCall)

### contact_center_voice_call:read:admin

view voice call information

**Associated APIs:**

- [List voice call logs](/docs/api/rest/reference/contact-center/methods/#operation/listVoiceCall)
