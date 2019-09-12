# User Table

[ <<< Back ](Database-Overview)


| Field Name | Field Description |
|:-----------|:------------------|
| abalobi_id__c | Algorithmically generated unique ID assigned to user. Typically firstname_surname. |
| abalobi_internal_comments__c | Comments about the user as recorded by ABALOBI staff |
| abalobi_nickname__c | Nickname entered during registration - informal name fishers are typically known by in their communities |
| abalobi_role__c | Not in use |
| abalobi_usertype__c | As per Ablb_User_Type__c. Comma-separated if multiple usertypes are assigned. |
| boat_id__c | (Not in use) Abalobi ID of boats registered on the system. Typically includes the boat owner's first and last name, and looks like "boat_firstname_lastname" |
| CommunityNickname__c | (Not in use) SalesForcefield |
| contact_mobile_num__c | Primary mobile number for this user. May include the country code. Numbers without country code are South African. |
| date_of_birth__c | User's date of birth, yyyy-mm-dd. Sometimes defaults to '1970-01-01' if not supplied. |
| date_registered_on_abalobi__c | Date user was registered, yyyy-mm-dd |
| device_mobile_num__c | (No longer used) Previously used to distinguish when multiple devices in use |
| Email__c | User's email (if this ends in either @a.b or @abalobi.login, user did not have an email address of their own at the time of signup.)|
| email_is_my_own__c | Does this email address belong to the user? true or false |
| FirstName__c | First name |
| FullPhotoUrl | (Not used) Salesforce Avatar URL |
| gender__c | Gender (male/female) |
| Id | Unique record ID |
| id_number__c | User's national ID Number |
| image_url__c | User's Abalobi profile picture URL |
| Is_Landing_Site_Manager__c | (No longer used) |
| IsActive__c | Used to archive users (set to false) - prevents login without deleting user data |
| LastName | Last Name / Surname |
| managed_landing_site__c | (No longer used) If this user manages a landing site, which site do they manage? Refer to Ablb_Landing_Site__c |
| ODK_device_id__c | (No longer used) UUID of device this user uses to log their catch, generated from ODK Collect |
| ODK_name__c | (No longer used) |
| ODK_name_manual__c | (No longer used) |
| preferred_language__c | User's preferred language |
| primary_community__c | User's primary fishing community |
| share_data_with_daff__c | Has this user allowed their information to be shared with DAFF? true/false |
| share_data_with_local_impl__c | Has this user allowed their information to be shared with their local fishing manager? true/false |
| SMS_number__c | (No longer used - see contact_mobile_num__c) |
| Username__c |  Username, used to login to fisher app. E-mail address format. Usually auto-generated and not an actual e-mail address |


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
