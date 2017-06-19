[ <<< Back ](Database-Overview)

# Boat Table


| Field Name | Field Description |
|:-----------|:------------------|
| date_registered_on_abalobi__c | Date boat was registered using the registration app. yyyy-mm-dd |
| date_registration_expires__c | Date boat registration licence expires. yyyy-mm-dd |
| display_name__c | Name of boat |
| engine_capacity_total__c | Boat engine capacity (can be either in cc or horse power, specified in the field below) |
| engine_capacity_units__c | Measurement unit for boat engine capacity (cc or hp) |
| Id | Salesforce: ID field |
| image_url__c | URL to image of this boat, stored on Abalobi Cloudinary account |
| length_m__c | Length of boat in metres |
| lkup_owner_id__c | Salesforce ID of boat owner |
| num_engines__c | Number of engines on boat |
| registration_number__c | Boat licence registration number |
| type__c | Boat type (can be bakkie, chukkie, speedboat) |
| unique_ext_id__c | Abalobi ID of boat (unlinked), used to lookup boat records from the User table |

### Undocumented Fields
| Field Name | Field Description |
|:-----------|:------------------|
| owner_other__c | REPLACE_ME |

### Salesforce Fields

| Field Name | Field Description |
|:-----------|:------------------|
| CreatedById | Salesforce Field |
| CreatedDate | Salesforce Field |
| IsDeleted | Salesforce Field |
| LastModifiedById | Salesforce Field |
| LastModifiedDate | Salesforce Field |
| LastReferencedDate | Salesforce Field |
| LastViewedDate | Salesforce Field |
| Name | Salesforce Field |
| OwnerId | Salesforce Field |
| SystemModstamp | Salesforce Field |