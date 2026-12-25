# Classic OAuth Scopes — Account, Billing, Calendar

> Source: https://developers.zoom.us/docs/integrations/oauth-scopes/ — scope descriptions and associated-API lists as captured there. Open the source to confirm a scope is still current before relying on it.

## Account
### account:master

View and manage sub accounts

**Associated APIs:**

- [Update the account owner](/docs/api/rest/reference/account/ma/#operation/UpdateTheAccountOwner)
- [Get sub account details](/docs/api/rest/reference/account/ma/#operation/GetSubAccountDetails)
- [Get account's managed domains](/docs/api/rest/reference/account/ma/#operation/accountManagedDomain)
- [List upcoming renewal accounts](/docs/api/rest/reference/billing/ma/#operation/Getupcomingrenewalaccounts)
- [Delete virtual background files](/docs/api/rest/reference/account/ma/#operation/delVB)
- [Create a sub account](/docs/api/rest/reference/account/ma/#operation/accountCreate)
- [Update options](/docs/api/rest/reference/account/ma/#operation/UpdateOptions)
- [Get plan usage](/docs/api/rest/reference/billing/ma/#operation/GetPlanUsage)
- [Get account's trusted domains](/docs/api/rest/reference/account/ma/#operation/accountTrustedDomain)
- [List sub accounts](/docs/api/rest/reference/account/ma/#operation/accounts)
- [Disassociate a sub account](/docs/api/rest/reference/account/ma/#operation/DisassociateASubAccount)
- [Upload virtual background files](/docs/api/rest/reference/account/ma/#operation/uploadVB)

### account:read:admin

View account info

**Associated APIs:**

- [Get locked settings](/docs/api/rest/reference/account/methods/#operation/getAccountLockSettings)
- [Get indicators settings](/docs/api/rest/reference/iq/methods/#operation/accountIndicatorsSettings)
- [Get an account's webinar registration settings](/docs/api/rest/reference/account/ma/#operation/accountSettingsRegistration)
- [Get account settings](/docs/api/rest/reference/account/ma/#operation/accountSettings)
- [Get account's managed domains](/docs/api/rest/reference/account/methods/#operation/accountManagedDomain)
- [Get account's trusted domains](/docs/api/rest/reference/account/methods/#operation/accountTrustedDomain)
- [Get indicators settings [Deprecated]](/docs/api/rest/reference/iq/methods/#operation/accountSettingsIndicatorsDeprecated)

### account:write:admin

View and manage account info

**Associated APIs:**

- [Update locked settings](/docs/api/rest/reference/account/methods/#operation/UpdateLockedSettings)
- [Get locked settings](/docs/api/rest/reference/account/ma/#operation/getAccountLockSettings)
- [Get indicators settings](/docs/api/rest/reference/iq/methods/#operation/accountIndicatorsSettings)
- [Update the account owner](/docs/api/rest/reference/account/methods/#operation/UpdateTheAccountOwner)
- [Upload virtual background files](/docs/api/rest/reference/account/ma/#operation/uploadVB)
- [Update account settings](/docs/api/rest/reference/account/methods/#operation/accountSettingsUpdate)
- [Get indicators settings [Deprecated]](/docs/api/rest/reference/iq/methods/#operation/accountSettingsIndicatorsDeprecated)
- [Get an account's webinar registration settings](/docs/api/rest/reference/account/ma/#operation/accountSettingsRegistration)
- [Delete virtual background files](/docs/api/rest/reference/account/ma/#operation/delVB)
- [Update an account's webinar registration settings](/docs/api/rest/reference/account/ma/#operation/accountSettingsRegistrationUpdate)
- [Get account settings](/docs/api/rest/reference/account/ma/#operation/accountSettings)

## Billing
### billing:master

View and manage sub account's billing info

**Associated APIs:**

- [Subscribe an account to a plan](/docs/api/rest/reference/billing/ma/#operation/SubscribeAccountToAPlan)
- [Get invoice details](/docs/api/rest/reference/billing/ma/#operation/GetInvoiceDetails)
- [Cancel additional plans](/docs/api/rest/reference/billing/ma/#operation/CancelAdditionalPlans)
- [Get account plan information](/docs/api/rest/reference/billing/ma/#operation/GetAccountPlanInformation)
- [Generate sub accounts' billing invoice reports](/docs/api/rest/reference/billing/ma/#operation/generateSubInvoiceReport)
- [Get billing information](/docs/api/rest/reference/billing/ma/#operation/GetBillingInformation)
- [Delete subaccounts' billing invoice report](/docs/api/rest/reference/billing/ma/#operation/deleteBillingInvoiceReport)
- [Subscribe subaccount to an additional plan](/docs/api/rest/reference/billing/ma/#operation/SubscribeAccountToAnAdditionalPlan)
- [Update an account's additional plan](/docs/api/rest/reference/billing/ma/#operation/UpdateAnAccount'sAdditionalPlan)
- [Download an invoice file](/docs/api/rest/reference/billing/ma/#operation/downloadInvoicePDF)
- [Update a base plan](/docs/api/rest/reference/billing/ma/#operation/UpdateABasePlan)
- [List upcoming renewal accounts](/docs/api/rest/reference/billing/ma/#operation/Getupcomingrenewalaccounts)
- [List billing invoices](/docs/api/rest/reference/billing/ma/#operation/ListBillingInvoices)
- [List sub accounts' billing invoice reports](/docs/api/rest/reference/billing/ma/#operation/listSubInvoiceReport)
- [Download subaccounts' billing invoice reports](/docs/api/rest/reference/billing/ma/#operation/downloadBillingInvoiceReport)
- [Download an invoice file (v2)](/docs/api/rest/reference/billing/ma/#operation/downloadInvoicePDFFile)
- [Cancel a base plan](/docs/api/rest/reference/billing/ma/#operation/CancelABasePlan)
- [Update billing information](/docs/api/rest/reference/billing/ma/#operation/UpdateBillingInformation)
- [Get plan usage](/docs/api/rest/reference/billing/ma/#operation/GetPlanUsage)

## Calendar
### calendar:read

View calendar

**Associated APIs:**

- [Get the specified user calendar settings of the authenticated user](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getsetting)
- [Get the color definitions for calendars and events](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getcolor)
- [Query freebusy information for a set of calendars](/docs/api/rest/reference/zoom-calendar/methods/#operation/Queryfreebusy)
- [List ACL rules of specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Listacl)
- [List all user calendar settings of the authenticated user](/docs/api/rest/reference/zoom-calendar/methods/#operation/Listsettings)
- [Get a specified calendar from the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/GetcalendarList)
- [Get the specified event on the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getevent)
- [List events on the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Listevent)
- [List the calendars in the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/ListcalendarList)
- [Get the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getcalendar)
- [List all instances of the specified recurring event](/docs/api/rest/reference/zoom-calendar/methods/#operation/Instanceevent)
- [Get the specified ACL rule](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getacl)

### calendar:read:admin

View calendar

**Associated APIs:**

- [Get the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getcalendar)
- [Get the specified event on the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getevent)
- [Query freebusy information for a set of calendars](/docs/api/rest/reference/zoom-calendar/methods/#operation/Queryfreebusy)
- [List ACL rules of specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Listacl)
- [Get the specified user calendar settings of the authenticated user](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getsetting)
- [List all user calendar settings of the authenticated user](/docs/api/rest/reference/zoom-calendar/methods/#operation/Listsettings)
- [List all instances of the specified recurring event](/docs/api/rest/reference/zoom-calendar/methods/#operation/Instanceevent)
- [Get the color definitions for calendars and events](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getcolor)
- [Get the specified ACL rule](/docs/api/rest/reference/zoom-calendar/methods/#operation/Getacl)
- [List events on the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Listevent)
- [Get a specified calendar from the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/GetcalendarList)
- [List the calendars in the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/ListcalendarList)

### calendar:write

Manage calendar

**Associated APIs:**

- [Insert an existing calendar to the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/InsertcalendarList)
- [Insert a new event to the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Insertevent)
- [Quick add an event to the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Quickaddevent)
- [Delete a calendar owned by a user](/docs/api/rest/reference/zoom-calendar/methods/#operation/Deletecalendar)
- [Move the specified event from a calendar to another specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Moveevent)
- [Update the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Patchcalendar)
- [Import event to the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Importevent)
- [Create a new secondary calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Insertcalendar)
- [Create a new ACL rule](/docs/api/rest/reference/zoom-calendar/methods/#operation/Insertacl)
- [Delete an existing ACL rule](/docs/api/rest/reference/zoom-calendar/methods/#operation/Deleteacl)
- [Delete an existing calendar from the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/DeletecalendarList)
- [Update the specified event on the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Patchevent)
- [Update the specified ACL rule](/docs/api/rest/reference/zoom-calendar/methods/#operation/Patchacl)
- [Update an existing calendar in the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/PatchcalendarList)
- [Patch the specified user calendar settings of the authenticated user](/docs/api/rest/reference/zoom-calendar/methods/#operation/Patchsetting)
- [Delete an existing event from the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Deleteevent)

### calendar:write:admin

Manage calendar

**Associated APIs:**

- [Delete an existing ACL rule](/docs/api/rest/reference/zoom-calendar/methods/#operation/Deleteacl)
- [Create a new ACL rule](/docs/api/rest/reference/zoom-calendar/methods/#operation/Insertacl)
- [Delete an existing event from the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Deleteevent)
- [Quick add an event to the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Quickaddevent)
- [Delete an existing calendar from the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/DeletecalendarList)
- [Update the specified event on the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Patchevent)
- [Insert an existing calendar to the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/InsertcalendarList)
- [Insert a new event to the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Insertevent)
- [Create a new secondary calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Insertcalendar)
- [Update an existing calendar in the user's own calendarList](/docs/api/rest/reference/zoom-calendar/methods/#operation/PatchcalendarList)
- [Patch the specified user calendar settings of the authenticated user](/docs/api/rest/reference/zoom-calendar/methods/#operation/Patchsetting)
- [Import event to the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Importevent)
- [Update the specified ACL rule](/docs/api/rest/reference/zoom-calendar/methods/#operation/Patchacl)
- [Update the specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Patchcalendar)
- [Delete a calendar owned by a user](/docs/api/rest/reference/zoom-calendar/methods/#operation/Deletecalendar)
- [Move the specified event from a calendar to another specified calendar](/docs/api/rest/reference/zoom-calendar/methods/#operation/Moveevent)
