# Classic OAuth Scopes — Mail, Marketplace, Meeting, NumberManagement, PAC

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## Mail
### mail:read

Read user’s own mailbox content.

**Associated APIs:**

- [Get the specified attachment for an email](/docs/api/rest/reference/zoom-mail/methods/#operation/get_email_attachment)
- [List labels in the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_labels_in_mailbox)
- [Get the specified email thread](/docs/api/rest/reference/zoom-mail/methods/#operation/get_email_thread)
- [Get the mailbox profile](/docs/api/rest/reference/zoom-mail/methods/#operation/get_mailbox_profile)
- [List email threads from the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_email_threads)
- [Get the specified draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/get_draft_email)
- [List delegates on the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_mailbox_delegates)
- [Get the specified email](/docs/api/rest/reference/zoom-mail/methods/#operation/get_email)
- [List history of events for mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_mailbox_history)
- [List email filters](/docs/api/rest/reference/zoom-mail/methods/#operation/list_email_filters)
- [Get the specified email filter](/docs/api/rest/reference/zoom-mail/methods/#operation/get_email_filter)
- [Get the specified delegate on the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/get_mailbox_delegate)
- [Get mailbox vacation response setting](/docs/api/rest/reference/zoom-mail/methods/#operation/get_mail_vacation_response_setting)
- [List emails from draft folder](/docs/api/rest/reference/zoom-mail/methods/#operation/list_draft_emails)
- [Get the specified label in mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/get_label_in_mailbox)
- [List emails from the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_emails)

### mail:read:admin

Read all mailboxes' content under the account, and account level settings.

**Associated APIs:**

- [Get the mailbox profile](/docs/api/rest/reference/zoom-mail/methods/#operation/get_mailbox_profile)
- [Get the specified attachment for an email](/docs/api/rest/reference/zoom-mail/methods/#operation/get_email_attachment)
- [Get the specified email filter](/docs/api/rest/reference/zoom-mail/methods/#operation/get_email_filter)
- [Get the specified email](/docs/api/rest/reference/zoom-mail/methods/#operation/get_email)
- [Get the specified draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/get_draft_email)
- [Get mailbox vacation response setting](/docs/api/rest/reference/zoom-mail/methods/#operation/get_mail_vacation_response_setting)
- [Get the specified label in mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/get_label_in_mailbox)
- [List emails from draft folder](/docs/api/rest/reference/zoom-mail/methods/#operation/list_draft_emails)
- [Get the specified delegate on the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/get_mailbox_delegate)
- [List emails from the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_emails)
- [List labels in the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_labels_in_mailbox)
- [Get the specified email thread](/docs/api/rest/reference/zoom-mail/methods/#operation/get_email_thread)
- [List history of events for mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_mailbox_history)
- [List email filters](/docs/api/rest/reference/zoom-mail/methods/#operation/list_email_filters)
- [List email threads from the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_email_threads)
- [List delegates on the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/list_mailbox_delegates)

### mail:write

Read and write user’s own mailbox content.

**Associated APIs:**

- [Delete an existing email thread](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_email_thread)
- [Create a new draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/create_draft_email)
- [Create a new email](/docs/api/rest/reference/zoom-mail/methods/#operation/create_email)
- [Delete an existing label from mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_label_from_mailbox)
- [Grant a new delegate access on the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/grant_mailbox_delegate)
- [Send out a draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/send_draft_email)
- [Update mailbox vacation response setting](/docs/api/rest/reference/zoom-mail/methods/#operation/update_mailbox_vacation_response_setting)
- [Batch modify the specified emails](/docs/api/rest/reference/zoom-mail/methods/#operation/batch_modify_emails)
- [Delete an existing draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_draft_email)
- [Revoke an existing delegate access from the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/revoke_mailbox_delegate)
- [Update the specified draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/update_draft_email)
- [Create a new label in mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/create_label_in_mailbox)
- [Patch the specified label in mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/patch_label_in_mailbox)
- [Send out an email](/docs/api/rest/reference/zoom-mail/methods/#operation/send_email)
- [Move the specified thread out of TRASH folder](/docs/api/rest/reference/zoom-mail/methods/#operation/untrash_email_thread)
- [Delete an existing email](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_email)
- [Move the specified thread to TRASH folder](/docs/api/rest/reference/zoom-mail/methods/#operation/trash_email_thread)
- [Update the specified label in mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/update_label_in_mailbox)
- [Update the specified email](/docs/api/rest/reference/zoom-mail/methods/#operation/update_email)
- [Update the specified thread](/docs/api/rest/reference/zoom-mail/methods/#operation/update_email_thread)
- [Batch delete the specified emails](/docs/api/rest/reference/zoom-mail/methods/#operation/batch_delete_emails)
- [Move the specified email to TRASH folder](/docs/api/rest/reference/zoom-mail/methods/#operation/trash_email)
- [Move the specified email out of TRASH folder](/docs/api/rest/reference/zoom-mail/methods/#operation/untrash_email)
- [Create an email filter](/docs/api/rest/reference/zoom-mail/methods/#operation/create_email_filter)
- [Delete the specified email filter](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_email_filter)

### mail:write:admin

Read and write all mailboxes' content under the account, and account level settings.

**Associated APIs:**

- [Update mailbox vacation response setting](/docs/api/rest/reference/zoom-mail/methods/#operation/update_mailbox_vacation_response_setting)
- [Delete an existing label from mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_label_from_mailbox)
- [Move the specified thread to TRASH folder](/docs/api/rest/reference/zoom-mail/methods/#operation/trash_email_thread)
- [Update the specified thread](/docs/api/rest/reference/zoom-mail/methods/#operation/update_email_thread)
- [Revoke an existing delegate access from the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/revoke_mailbox_delegate)
- [Move the specified email out of TRASH folder](/docs/api/rest/reference/zoom-mail/methods/#operation/untrash_email)
- [Delete an existing email thread](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_email_thread)
- [Batch modify the specified emails](/docs/api/rest/reference/zoom-mail/methods/#operation/batch_modify_emails)
- [Create a new draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/create_draft_email)
- [Update the specified draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/update_draft_email)
- [Patch the specified label in mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/patch_label_in_mailbox)
- [Move the specified email to TRASH folder](/docs/api/rest/reference/zoom-mail/methods/#operation/trash_email)
- [Update the specified label in mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/update_label_in_mailbox)
- [Delete an existing draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_draft_email)
- [Send out a draft email](/docs/api/rest/reference/zoom-mail/methods/#operation/send_draft_email)
- [Update the specified email](/docs/api/rest/reference/zoom-mail/methods/#operation/update_email)
- [Send out an email](/docs/api/rest/reference/zoom-mail/methods/#operation/send_email)
- [Create a new email](/docs/api/rest/reference/zoom-mail/methods/#operation/create_email)
- [Create an email filter](/docs/api/rest/reference/zoom-mail/methods/#operation/create_email_filter)
- [Move the specified thread out of TRASH folder](/docs/api/rest/reference/zoom-mail/methods/#operation/untrash_email_thread)
- [Delete an existing email](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_email)
- [Delete the specified email filter](/docs/api/rest/reference/zoom-mail/methods/#operation/delete_email_filter)
- [Create a new label in mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/create_label_in_mailbox)
- [Grant a new delegate access on the mailbox](/docs/api/rest/reference/zoom-mail/methods/#operation/grant_mailbox_delegate)
- [Batch delete the specified emails](/docs/api/rest/reference/zoom-mail/methods/#operation/batch_delete_emails)

## Marketplace
### marketplace_app:master

View and manage sub accounts' marketplace app info

**Associated APIs:**

- [Create apps](/docs/api/rest/reference/marketplace/ma/#operation/CreateApps)

### marketplace_app:read

View your marketplace app information

**Associated APIs:**

- [Get information about an app](/docs/api/rest/reference/marketplace/methods/#operation/getAppInfo)
- [Get a user's app requests](/docs/api/rest/reference/marketplace/methods/#operation/getUserAppRequests)
- [Validate an app manifest](/docs/api/rest/reference/marketplace/methods/#operation/validatingManifest)
- [Export an app manifest from an existing app](/docs/api/rest/reference/marketplace/methods/#operation/getAppManifest)
- [Get webhook logs](/docs/api/rest/reference/marketplace/methods/#operation/getWebhookLogs)

### marketplace_app:read:admin

View marketplace app information for the account

**Associated APIs:**

- [Export an app manifest from an existing app](/docs/api/rest/reference/marketplace/methods/#operation/getAppManifest)
- [Get a user's app requests](/docs/api/rest/reference/marketplace/methods/#operation/getUserAppRequests)
- [Get an app's user requests](/docs/api/rest/reference/marketplace/methods/#operation/getAppUserRequests)
- [Get webhook logs](/docs/api/rest/reference/marketplace/methods/#operation/getWebhookLogs)
- [Validate an app manifest](/docs/api/rest/reference/marketplace/methods/#operation/validatingManifest)
- [Get information about an app](/docs/api/rest/reference/marketplace/methods/#operation/getAppInfo)
- [List apps](/docs/api/rest/reference/marketplace/methods/#operation/ListApps)

### marketplace_app:write

Edit marketplace app

**Associated APIs:**

- [Deletes an app](/docs/api/rest/reference/marketplace/methods/#operation/deleteApp)
- [Create apps](/docs/api/rest/reference/marketplace/methods/#operation/CreateApps)
- [Update an app by manifest](/docs/api/rest/reference/marketplace/methods/#operation/updateAppByManifest)

### marketplace_app:write:admin

View and Manage marketplace app information for the account

**Associated APIs:**

- [Enable or disable user app subscription](/docs/api/rest/reference/marketplace/methods/#operation/Enable/Disableuserappsubscription)
- [Update app pre approval setting](/docs/api/rest/reference/marketplace/methods/#operation/Updateapppreapprovalsetting)
- [Add app allow requests for users](/docs/api/rest/reference/marketplace/methods/#operation/AddAppAllowRequestsForUsers)
- [Generate Zoom App Deeplink](/docs/api/rest/reference/marketplace/methods/#operation/GenerateZoomAppDeeplink)
- [Update an app by manifest](/docs/api/rest/reference/marketplace/methods/#operation/updateAppByManifest)
- [Create apps](/docs/api/rest/reference/marketplace/methods/#operation/CreateApps)
- [Update app's request status](/docs/api/rest/reference/marketplace/methods/#operation/updateAppRequestStatus)
- [Deletes an app](/docs/api/rest/reference/marketplace/methods/#operation/deleteApp)

### marketplace_custom_fields:read

Read custom field values

**Associated APIs:**

- [Get user's custom field values](/docs/api/rest/reference/marketplace/methods/#operation/getCustomFieldValues)

### marketplace_custom_fields:read:admin

Read custom field values

**Associated APIs:**

- [Get user's custom field values](/docs/api/rest/reference/marketplace/methods/#operation/getCustomFieldValues)

### marketplace_entitlement:read

View entitlements

**Associated APIs:**

- [Get app user entitlements](/docs/api/rest/reference/marketplace/methods/#operation/getAppUserEntitlementRequests)
- [Get a user's entitlements](/docs/api/rest/reference/marketplace/methods/#operation/getUserEntitlementRequests)

### marketplace_entitlement:read:admin

View entitlements

**Associated APIs:**

- [Get app user entitlements](/docs/api/rest/reference/marketplace/methods/#operation/getAppUserEntitlementRequests)
- [Get a user's entitlements](/docs/api/rest/reference/marketplace/methods/#operation/getUserEntitlementRequests)

## Meeting
### information_barriers:read:admin

View information barriers

**Associated APIs:**

- [List information Barrier policies](/docs/api/rest/reference/account/methods/#operation/InformationBarriersList)
- [Get an Information Barrier policy by ID](/docs/api/rest/reference/account/methods/#operation/InformationBarriersGet)

### information_barriers:read:master

View information barriers

**Associated APIs:**

- [Get an Information Barrier policy by ID](/docs/api/rest/reference/account/ma/#operation/InformationBarriersGet)
- [List information Barrier policies](/docs/api/rest/reference/account/ma/#operation/InformationBarriersList)

### information_barriers:write:admin

View and manage information barriers

**Associated APIs:**

- [Remove an Information Barrier policy](/docs/api/rest/reference/account/methods/#operation/InformationBarriersDelete)
- [Create an Information Barrier policy](/docs/api/rest/reference/account/methods/#operation/InformationBarriersCreate)
- [Update an Information Barriers policy](/docs/api/rest/reference/account/methods/#operation/InformationBarriersUpdate)

### information_barriers:write:master

View and manage information barriers

**Associated APIs:**

- [Remove an Information Barrier policy](/docs/api/rest/reference/account/ma/#operation/InformationBarriersDelete)
- [Create an Information Barrier policy](/docs/api/rest/reference/account/ma/#operation/InformationBarriersCreate)
- [Update an Information Barriers policy](/docs/api/rest/reference/account/ma/#operation/InformationBarriersUpdate)

### meeting:master

View and manage sub account's user meetings

**Associated APIs:**

- [List meeting registrants](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRegistrants)
- [List meeting templates](/docs/api/rest/reference/zoom-api/ma/#operation/listMeetingTemplates)
- [Update livestream status](/docs/api/rest/reference/zoom-api/ma/#operation/meetingLiveStreamStatusUpdate)
- [List registration questions](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRegistrantsQuestionsGet)
- [Add a meeting registrant](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRegistrantCreate)
- [Create a meeting template from an existing meeting](/docs/api/rest/reference/zoom-api/ma/#operation/meetingTemplateCreate)
- [List past meeting instances](/docs/api/rest/reference/zoom-api/ma/#operation/pastMeetings)
- [List meetings](/docs/api/rest/reference/zoom-api/ma/#operation/meetings)
- [Use in-meeting controls](/docs/api/rest/reference/zoom-api/ma/#operation/inMeetingControl)
- [Create a meeting](/docs/api/rest/reference/zoom-api/ma/#operation/meetingCreate)
- [Get a meeting survey](/docs/api/rest/reference/zoom-api/ma/#operation/meetingSurveyGet)
- [Update a meeting](/docs/api/rest/reference/zoom-api/ma/#operation/meetingUpdate)
- [Update a meeting survey](/docs/api/rest/reference/zoom-api/ma/#operation/meetingSurveyUpdate)
- [Delete a meeting registrant](/docs/api/rest/reference/zoom-api/ma/#operation/meetingregistrantdelete)
- [List meeting polls](/docs/api/rest/reference/zoom-api/ma/#operation/meetingPolls)
- [Create a meeting's invite links](/docs/api/rest/reference/zoom-api/ma/#operation/meetingInviteLinksCreate)
- [Get livestream details](/docs/api/rest/reference/zoom-api/ma/#operation/getMeetingLiveStreamDetails)
- [Update registration questions](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRegistrantQuestionUpdate)
- [Get a meeting registrant](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRegistrantGet)
- [Update registrant's status](/docs/api/rest/reference/zoom-api/ma/#operation/meetingRegistrantStatus)
- [Get meeting invitation](/docs/api/rest/reference/zoom-api/ma/#operation/meetingInvitation)
- [Perform batch registration](/docs/api/rest/reference/zoom-api/ma/#operation/addBatchRegistrants)
- [Update a meeting poll](/docs/api/rest/reference/zoom-api/ma/#operation/meetingPollUpdate)
- [Get a meeting](/docs/api/rest/reference/zoom-api/ma/#operation/meeting)
- [Get a meeting poll](/docs/api/rest/reference/zoom-api/ma/#operation/meetingPollGet)
- [Delete a meeting survey](/docs/api/rest/reference/zoom-api/ma/#operation/meetingSurveyDelete)
- [Delete a meeting poll](/docs/api/rest/reference/zoom-api/ma/#operation/meetingPollDelete)
- [Delete a meeting](/docs/api/rest/reference/zoom-api/ma/#operation/meetingDelete)
- [Update meeting status](/docs/api/rest/reference/zoom-api/ma/#operation/meetingStatus)
- [Update a livestream](/docs/api/rest/reference/zoom-api/ma/#operation/meetingLiveStreamUpdate)
- [Get meeting's token](/docs/api/rest/reference/zoom-api/ma/#operation/meetingToken)
- [Create a meeting poll](/docs/api/rest/reference/zoom-api/ma/#operation/meetingPollCreate)
- [Perform batch poll creation](/docs/api/rest/reference/zoom-api/ma/#operation/createBatchPolls)

### meeting:read

View your meetings

**Associated APIs:**

- [Get livestream details](/docs/api/rest/reference/zoom-api/methods/#operation/getMeetingLiveStreamDetails)
- [List past meeting instances](/docs/api/rest/reference/zoom-api/methods/#operation/pastMeetings)
- [Get a meeting survey](/docs/api/rest/reference/zoom-api/methods/#operation/meetingSurveyGet)
- [Get a meeting registrant](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantGet)
- [List meetings](/docs/api/rest/reference/zoom-api/methods/#operation/meetings)
- [Get a meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meeting)
- [List past meeting's poll results](/docs/api/rest/reference/zoom-api/methods/#operation/listPastMeetingPolls)
- [Get past meeting details](/docs/api/rest/reference/zoom-api/methods/#operation/pastMeetingDetails)
- [List past meetings' Q&A](/docs/api/rest/reference/zoom-api/methods/#operation/listPastMeetingQA)
- [List meeting templates](/docs/api/rest/reference/zoom-api/methods/#operation/listMeetingTemplates)
- [Get past meeting participants](/docs/api/rest/reference/zoom-api/methods/#operation/pastMeetingParticipants)
- [List registration questions](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantsQuestionsGet)
- [Get meeting invitation](/docs/api/rest/reference/zoom-api/methods/#operation/meetingInvitation)
- [List meeting registrants](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrants)
- [Get a meeting poll](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPollGet)
- [List meeting polls](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPolls)
- [List upcoming meetings](/docs/api/rest/reference/zoom-api/methods/#operation/listUpcomingMeeting)
- [Get meeting's token](/docs/api/rest/reference/zoom-api/methods/#operation/meetingToken)

### meeting:read:admin

View all user meetings

**Associated APIs:**

- [Get livestream details](/docs/api/rest/reference/zoom-api/methods/#operation/getMeetingLiveStreamDetails)
- [List past meeting's poll results](/docs/api/rest/reference/zoom-api/methods/#operation/listPastMeetingPolls)
- [List meeting polls](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPolls)
- [Get a meeting survey](/docs/api/rest/reference/zoom-api/methods/#operation/meetingSurveyGet)
- [List past meetings' Q&A](/docs/api/rest/reference/zoom-api/methods/#operation/listPastMeetingQA)
- [List past meeting instances](/docs/api/rest/reference/zoom-api/methods/#operation/pastMeetings)
- [Get past meeting participants](/docs/api/rest/reference/zoom-api/methods/#operation/pastMeetingParticipants)
- [List meetings](/docs/api/rest/reference/zoom-api/methods/#operation/meetings)
- [Get a meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meeting)
- [Get past meeting details](/docs/api/rest/reference/zoom-api/methods/#operation/pastMeetingDetails)
- [List meeting templates](/docs/api/rest/reference/zoom-api/methods/#operation/listMeetingTemplates)
- [List meeting registrants](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrants)
- [List upcoming meetings](/docs/api/rest/reference/zoom-api/methods/#operation/listUpcomingMeeting)
- [List registration questions](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantsQuestionsGet)
- [Get meeting's token](/docs/api/rest/reference/zoom-api/methods/#operation/meetingToken)
- [Get meeting invitation](/docs/api/rest/reference/zoom-api/methods/#operation/meetingInvitation)
- [Get a meeting registrant](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantGet)
- [Get a meeting poll](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPollGet)

### meeting:write

View and manage your meetings

**Associated APIs:**

- [Update registrant's status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantStatus)
- [Add a meeting app](/docs/api/rest/reference/zoom-api/methods/#operation/meetingAppAdd)
- [Update livestream status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLiveStreamStatusUpdate)
- [Add a meeting registrant](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantCreate)
- [Delete a meeting poll](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPollDelete)
- [Update a meeting poll](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPollUpdate)
- [Delete a meeting survey](/docs/api/rest/reference/zoom-api/methods/#operation/meetingSurveyDelete)
- [Delete a meeting registrant](/docs/api/rest/reference/zoom-api/methods/#operation/meetingregistrantdelete)
- [Delete a live meeting message](/docs/api/rest/reference/zoom-api/methods/#operation/deleteMeetingChatMessageById)
- [Update registration questions](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantQuestionUpdate)
- [Create a meeting poll](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPollCreate)
- [Perform batch poll creation](/docs/api/rest/reference/zoom-api/methods/#operation/createBatchPolls)
- [Perform batch registration](/docs/api/rest/reference/zoom-api/methods/#operation/addBatchRegistrants)
- [Create a meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meetingCreate)
- [Delete a meeting app](/docs/api/rest/reference/zoom-api/methods/#operation/meetingAppDelete)
- [Update a meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meetingUpdate)
- [Create a meeting's invite links](/docs/api/rest/reference/zoom-api/methods/#operation/meetingInviteLinksCreate)
- [Update a livestream](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLiveStreamUpdate)
- [Update a meeting survey](/docs/api/rest/reference/zoom-api/methods/#operation/meetingSurveyUpdate)
- [Update meeting status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingStatus)
- [Delete a meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meetingDelete)
- [Create a meeting template from an existing meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meetingTemplateCreate)
- [Use in-meeting controls](/docs/api/rest/reference/zoom-api/methods/#operation/inMeetingControl)
- [Update participant Real-Time Media Streams (RTMS) app status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRTMSStatusUpdate)
- [Update a live meeting message](/docs/api/rest/reference/zoom-api/methods/#operation/updateMeetingChatMessageById)

### meeting:write:admin

View and manage all user meetings

**Associated APIs:**

- [Update a livestream](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLiveStreamUpdate)
- [Perform batch registration](/docs/api/rest/reference/zoom-api/methods/#operation/addBatchRegistrants)
- [Create a meeting template from an existing meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meetingTemplateCreate)
- [Delete a meeting app](/docs/api/rest/reference/zoom-api/methods/#operation/meetingAppDelete)
- [Create a meeting's invite links](/docs/api/rest/reference/zoom-api/methods/#operation/meetingInviteLinksCreate)
- [Update a meeting survey](/docs/api/rest/reference/zoom-api/methods/#operation/meetingSurveyUpdate)
- [Update meeting status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingStatus)
- [Delete a live meeting message](/docs/api/rest/reference/zoom-api/methods/#operation/deleteMeetingChatMessageById)
- [Update a live meeting message](/docs/api/rest/reference/zoom-api/methods/#operation/updateMeetingChatMessageById)
- [Use in-meeting controls](/docs/api/rest/reference/zoom-api/methods/#operation/inMeetingControl)
- [Update participant Real-Time Media Streams (RTMS) app status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRTMSStatusUpdate)
- [Delete a meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meetingDelete)
- [Create a meeting poll](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPollCreate)
- [Delete a meeting survey](/docs/api/rest/reference/zoom-api/methods/#operation/meetingSurveyDelete)
- [Add a meeting app](/docs/api/rest/reference/zoom-api/methods/#operation/meetingAppAdd)
- [Update livestream status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLiveStreamStatusUpdate)
- [Add a meeting registrant](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantCreate)
- [Delete a meeting registrant](/docs/api/rest/reference/zoom-api/methods/#operation/meetingregistrantdelete)
- [Delete a meeting poll](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPollDelete)
- [Perform batch poll creation](/docs/api/rest/reference/zoom-api/methods/#operation/createBatchPolls)
- [Create a meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meetingCreate)
- [Update a meeting](/docs/api/rest/reference/zoom-api/methods/#operation/meetingUpdate)
- [Update registrant's status](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantStatus)
- [Update a meeting poll](/docs/api/rest/reference/zoom-api/methods/#operation/meetingPollUpdate)
- [Update registration questions](/docs/api/rest/reference/zoom-api/methods/#operation/meetingRegistrantQuestionUpdate)

### meeting:write:admin:sip_dialing

Get CRC dial string with passcode

**Associated APIs:**

- [Get a meeting SIP URI with passcode](/docs/api/rest/reference/zoom-api/methods/#operation/getSipDialingWithPasscode)

### meeting:write:sip_dialing

Get CRC dial string with passcode

**Associated APIs:**

- [Get a meeting SIP URI with passcode](/docs/api/rest/reference/zoom-api/methods/#operation/getSipDialingWithPasscode)

### meeting_summary:master

View and manage sub account's user meeting summaries

**Associated APIs:**

- [Get a meeting or webinar summary](/docs/api/rest/reference/zoom-api/ma/#operation/Getameetingsummary)
- [List an account's meeting or webinar summaries](/docs/api/rest/reference/zoom-api/ma/#operation/Listmeetingsummaries)
- [Delete a meeting or webinar summary](/docs/api/rest/reference/zoom-api/ma/#operation/Deletemeetingorwebinarsummary)

### meeting_summary:read

View your meeting summaries

**Associated APIs:**

- [Get a meeting or webinar summary](/docs/api/rest/reference/zoom-api/methods/#operation/Getameetingsummary)

### meeting_summary:read:admin

View all user meeting summaries

**Associated APIs:**

- [List an account's meeting or webinar summaries](/docs/api/rest/reference/zoom-api/methods/#operation/Listmeetingsummaries)
- [Get a meeting or webinar summary](/docs/api/rest/reference/zoom-api/methods/#operation/Getameetingsummary)

### meeting_token:read:admin:live_streaming

View live streaming meeting token information

**Associated APIs:**

- [Get a meeting's join token for live streaming](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLiveStreamingJoinToken)

### meeting_token:read:admin:local_archiving

View local archiving meeting token information

**Associated APIs:**

- [Get a meeting's archive token for local archiving](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLocalArchivingArchiveToken)

### meeting_token:read:admin:local_recording

This scope allows an app to view an account's users' local recording meeting token information

**Associated APIs:**

- [Get a meeting's join token for local recording](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLocalRecordingJoinToken)

### meeting_token:read:live_streaming

View live streaming meeting token information

**Associated APIs:**

- [Get a meeting's join token for live streaming](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLiveStreamingJoinToken)

### meeting_token:read:local_recording

This scope allows an app to view a user's local recording meeting token information

**Associated APIs:**

- [Get a meeting's join token for local recording](/docs/api/rest/reference/zoom-api/methods/#operation/meetingLocalRecordingJoinToken)

## NumberManagement
### number_management_numbers:read:admin

View all phone number detail in "Number Management".

### number_management_numbers:read:master

View and manage sub account's phone number detail in "Number Management".

### number_management_numbers:write:admin

Manage phone number detail in "Number Management".

### number_management_numbers:write:master

Manage sub account's phone number detail in "Number Management".

## PAC
### pac:master

**Associated APIs:**

- [List a user's PAC accounts](/docs/api/rest/reference/zoom-api/ma/#operation/userPACs)

### pac:read

View your audio conference info

**Associated APIs:**

- [List a user's PAC accounts](/docs/api/rest/reference/zoom-api/methods/#operation/userPACs)

### pac:read:admin

View all users' audio conference info

**Associated APIs:**

- [List a user's PAC accounts](/docs/api/rest/reference/zoom-api/methods/#operation/userPACs)
