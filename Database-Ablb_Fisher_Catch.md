# Fisher Catch Table

Single catch records, each containing a single species. Each catch belongs to a trip record.

[ <<< Back ](Database-Overview)

Below is a list of fields in this table:

| Field Name | Field Description |
|:-----------|:------------------|
| alloc_coop_crates__c | Number of crates (if any) allocated to be sold to the fisher's co-operative |
| alloc_coop_number__c | Number of individual items in the catch (if any) allocated to be sold to the fisher's co-operative |
| alloc_coop_weight_kg__c | Weight portion of the entire batch (if any) allocated to be sold to the fisher's co-operative |
| alloc_self_crates__c | Number of crates (if any) allocated to be kept by the fisher |
| alloc_self_number__c | Number of individual items in the catch (if any) allocated to be kept by the fisher |
| alloc_self_weight_kg__c | Weight portion of the entire batch (if any) allocated to be kept by the fisher |
| alloc_sold_crates__c | Number of crates (if any) allocated to be sold by the fisher to a third party |
| alloc_sold_number__c | Number of individual items in the catch (if any) allocated to be sold by the fisher to a third party |
| alloc_sold_weight_kg__c | Weight portion of the entire batch (if any) allocated to be sold by the fisher to a third party |
| bait_used_other__c | Bait used for this specific catch (typed in manually) |
| bait_used__c | Bait used for this specific catch (chosen from a list) |
| catch_qr_tag__c | QR code pointing to Abalobi Hook to Cook for traceability |
| coop_price_for_total_batch__c | Price agreed upon by Co-operative for the total batch |
| coop_price_per_crate__c | Price agreed upon by Co-operative for each crate  |
| coop_price_per_item__c | Price agreed upon by Co-operative for each item |
| coop_price_per_kg__c | Price agreed upon by Co-operative per kilogram |
| coop_price_type__c | Price type model. This can be either "kg", "item", "crate" or "batch" |
| CreatedById | SalesForce ID of user account responsible for creating this data (should always be the master admin account) |
| CreatedDate | Date this record was created in SalesForce |
| Id | SalesForce ID |
| lkup_species__c | REPLACE_ME |
| num_crates__c | Total number of crates in the catch |
| num_items__c | Total number of individual items in the catch |
| odk_parent_uuid__c | ODK unique ID string belonging to parent trip |
| other_price_for_total_batch__c | Price total batch will be sold for to a third party |
| other_price_per_crate__c | Price per crate (if any) for crates that will be sold by the fisher to a third party |
| other_price_per_item__c | Price per item (if any) that will be sold by the fisher to a third party |
| other_price_per_kg__c | Price per kilogram (if any) of items that will be sold to a third party |
| other_price_type__c | Price type model. This can be either "kg", "item", "crate" or "batch" |
| parent_trip__c | SalesForce ID of parent Fisher Trip record |
| species__c | Species this catch consists of (can only be one, chosen from list) |
| species_other__c | Species this catch consists of (should be single species, typed in manually) |
| weight_kg__c | Weight of entire catch in kg (can be empty) |
| func_income__c | UNUSED  |
| IsDeleted | SalesForce field  |
| LastActivityDate | SalesForce field  |
| LastModifiedById | SalesForce field  |
| LastModifiedDate | SalesForce field  |
| LastReferencedDate | SalesForce field  |
| LastViewedDate | SalesForce field  |
| Name | SalesForce field  |
| SystemModstamp | SalesForce field  |