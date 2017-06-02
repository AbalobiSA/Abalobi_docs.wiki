# Fisher Catch Table

Single catch records, each containing a single species. Each catch belongs to a trip record.

[ <<< Back ](Database-Overview)

Below is a list of fields in this table:

| Field Name | Field Description |
|:-----------|:------------------|
| alloc_coop_crates__c | Number of crates (if any) allocated to be sold to the fisher's co-operative |
| alloc_coop_number__c | Number of individual items (number of fish/shellfish) (if any) allocated to be sold to the fisher's co-operative |
| alloc_coop_weight_kg__c | Total weight (if any) of the species allocated to be sold to the fisher's co-operative |
| alloc_self_crates__c | Number of crates (if any) kept by the fisher |
| alloc_self_number__c | Number of individual items (number of fish/shellfish) (if any) kept by the fisher |
| alloc_self_weight_kg__c | Total weight (if any) of the species kept by the fisher |
| alloc_sold_crates__c | Number of crates (if any) sold by the fisher to a third party |
| alloc_sold_number__c | Number of individual items (number of fish/shellfish) (if any) sold by the fisher to a third party |
| alloc_sold_weight_kg__c | Total weight (if any) of the species sold by the fisher to a third party |
| bait_used_other__c | Bait used for this specific catch (typed in manually) |
| bait_used__c | Bait used for this specific catch (chosen from a list) |
| catch_qr_tag__c | Traceability URL from scanned QR code attached to catch. Can have multiple space-separated values|
| coop_price_for_total_batch__c | Price fisher offers to Co-operative for the total batch (often pre-agreed) |
| coop_price_per_crate__c | Price fisher offers to Co-operative for each crate (often pre-agreed) |
| coop_price_per_item__c | Price fisher offers to Co-operative for each item (often pre-agreed) |
| coop_price_per_kg__c | Price fisher offers to Co-operative per kilogram (often pre-agreed) |
| coop_price_type__c | Price type model. This can be either "kg", "item", "crate" or "batch". Only the corresponding coop_price_per_* field should be considered valid data. |
| CreatedById | SalesForce Field. Salesforce ID of user account responsible for creating this data (should always be the master admin account) |
| CreatedDate | SalesForce  Field. Date this record was created in SalesForce |
| Id | SalesForce  Field. SalesForce ID |
| lkup_species__c | SalesForce  Lookup of the species - allows linking to species information in queries. |
| num_crates__c | Total number of crates in the catch |
| num_items__c | Total number of individual items (number of fish/shellfish) in the catch |
| odk_parent_uuid__c | ODK unique ID string of the parent trip record |
| other_price_for_total_batch__c | Price total batch will be sold for to a third party |
| other_price_per_crate__c | Price per crate (if any) for crates that will be sold by the fisher to a third party |
| other_price_per_item__c | Price per item (if any) that will be sold by the fisher to a third party |
| other_price_per_kg__c | Price per kilogram (if any) of items that will be sold to a third party |
| other_price_type__c | Price type model. This can be either "kg", "item", "crate" or "batch" |
| parent_trip__c | SalesForce ID of parent Fisher Trip record - allows linking to trip information in queries. |
| species__c | Species this catch information pertains to (single value only, chosen from list, corresponds to a value in Ablb_Species__c) |
| species_other__c | Species this catch information pertains to (should be single species, typed in manually) |
| weight_kg__c | Weight of entire catch in kg (can be empty) |
| func_income__c | (not configured correctly at present) - SalesForce function field which totals the income recorded in this record for sale to coop and third parties  |
| IsDeleted | SalesForce field  |
| LastActivityDate | SalesForce field  |
| LastModifiedById | SalesForce field  |
| LastModifiedDate | SalesForce field  |
| LastReferencedDate | SalesForce field  |
| LastViewedDate | SalesForce field  |
| Name | SalesForce field - Typically timestamp of time data was received in SalesForce |
| SystemModstamp | SalesForce field  |