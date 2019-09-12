# Species Table

[ <<< Back ](Database-Overview)


| Field Name | Field Description |
|:-----------|:------------------|
| Ablb_sassi_id__c | ID Key of the species in the SASSI species information database |
| Ablb_Species_Writeup__c | Abalobi description of species displayed in HookToCook page |
| classification__c | Values: linefish, other |
| image_file__c | Name of the image file for this species, used in various apps. Be very careful when modifying this! |
| image_url__c | Link to cloud-hosted image for this species |
| name_afr__c | Afrikaans name of species |
| name_eng__c | English name of species |
| name_xh__c | isiXhosa name of species |
| priority_shore__c | Ranking priority for shore-based trip in logbook. Lower numbers are shown first in list.|
| priority__c | Ranking priority for boat-based trip in logbook. Lower numbers are shown first in list. |
| region__c | Coastal regions where the species occurs. Used in apps to filter species displayed in lists. Also present on Ablb_Community__c. |
| unique_ext_id__c | Abalobi unique human-readable species ID used across ABALOBI applications.
| | 10-character name that is shown on QR codes e-mailed to chefs buying from ABALOBI Marketplace.|
| trip_type__c | Types of trip on which this species can be caught. Multiple values are space-separated. Values: boat, shore, all   (all indicates both boat and shore). Used to filter species list in fisher logbook |

### Salesforce Fields

| Field Name | Field Description |
|:-----------|:------------------|
| CreatedById | Salesforce Field
| CreatedDate | Salesforce Field
| Id | Unique record ID |
| IsDeleted | Salesforce Field |
| LastModifiedById | Salesforce Field |
| LastModifiedDate | Salesforce Field |
| LastReferencedDate | Salesforce Field |
| LastViewedDate | Salesforce Field |
| Name | Salesforce Field |
| OwnerId | Salesforce Field |
| SystemModstamp | Salesforce Field |
