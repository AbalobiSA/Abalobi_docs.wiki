# User Table

[ <<< Back ](Database-Overview)


| Field Name | Field Description |
|:-----------|:------------------|
| abalobi_id__c | Algorithmically generated unique ID assigned to user. Typically firstname_surname. |
| abalobi_internal_comments__c | docs_coming_soon |
| abalobi_nickname__c | Nickname supplied by the registrant using the register app |
| abalobi_role__c | docs_coming_soon |
| abalobi_usertype__c | Users can have one or many roles in their community. Usertype will reflect their role; default is fisher, can be fisher_manager or fiser,fisher_manager if multiple roles are assigned. |
| boat_id__c | Abalobi ID of boats registered on the system. Typically includes the boat owner's first and last name, and looks like "boat_firstname_lastname" |
| CommunityNickname__c | Any nickname or short informal name fishers are typically known by in their communities will be specified here. |
| contact_mobile_num__c | Primary mobile number for this user |
| date_of_birth__c | User's date of birth, yyyy-mm-dd |
| date_registered_on_abalobi__c | Date user was registered, yyyy-mm-dd |
| device_mobile_num__c | docs_coming_soon |
| Email__c | User's primary email (if this ends in either @a.b or @abalobi.login, user did not have an email address of their own at the time of signup.)|
| email_is_my_own__c | Does this email address belong to the user? true or false |
| FirstName__c | Salesforce: First Name |
| FullPhotoUrl | Salesforce: Avatar URL |
| gender__c | Gender (male/female) |
| Id | Salesforce: Record ID field |
| id_number__c | User's South African ID Number |
| image_url__c | User's Abalobi Avatar/Profile picture URL |
| Is_Landing_Site_Manager__c | docs_coming_soon |
| IsActive__c | docs_coming_soon |
| IsDeleted | docs_coming_soon |
| LastName | Salesforce: Last Name |
| managed_landing_site__c | If this user manages a landing site, which site do they manage? (ablb id of landing site) |
| Name__c | Salesforce: Firstname + Surname |
| ODK_device_id__c | UUID of device this user uses to log their catch, generated from ODK Collect |
| ODK_name__c | docs_coming_soon |
| ODK_name_manual__c | docs_coming_soon |
| preferred_language__c | User's preferred language |
| primary_community__c | User's primary fishing community |
| sfid_old__c | docs_coming_soon |
| share_data_with_daff__c | Has this user allowed their information to be shared with DAFF? true/false |
| share_data_with_local_impl__c | Has this user allowed their information to be shared with their local fishing manager? true/false |
| SMS_number__c | docs_coming_soon |
| Username__c | Salesforce: Username, usually a duplicate of their email field. |


### Salesforce Fields

| Field Name | Field Description |
|:-----------|:------------------|
| LastModifiedById | Salesforce Field |
| LastModifiedDate | Salesforce Field |
| LastName__c | Salesforce Field |
| LastReferencedDate | Salesforce Field |
| LastViewedDate | Salesforce Field |
| SystemModstamp | Salesforce Field |
| OwnerId | Salesforce Field |
| CreatedById | Salesforce Field |
| CreatedDate | Salesforce Field |