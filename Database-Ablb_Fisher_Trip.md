# Fisher Trip Table

Single trip records, each containing one or many catches.

[ <<< Back ](Database-Overview)

Below is a list of fields in this table:

| Field Name | Field Description |
|:-----------|:------------------|
| all_or_self_only__c | Specifies whether the recorded catches are the total catch of the whole boat, or only of the fisher indicated (main_fisher_id__c). |
| boat_as_per_profile__c | Was this trip made on the boat registered to the main fisher's profile? yes or no field |
| boat_skipper_manual__c | Name of boat skipper for this trip, entered manually |
| boat_id__c | Unique identifier linking to a boat in Ablb_Boat__c. Only populated if boat_as_per_profile__c is yes |
| catch_has__c | Were species caught on this trip? (i.e. are their linked Ablb_Fisher_Catch__c records?) Yes or no |
| catch_method_list__c | Catch method(s) used on this trip |
| catch_specie_list__c | Species caught on this trip. Space-delimited list. **!!!!! Should not be used for stats/reporting !!!!!** - rather iterate over the linked Ablb_Fisher_Catch__c records. |
| comment_has__c | Does this trip have a comment entered by the main fisher? yes or no |
| comment_image2_url__c | URL of image supplied with comments (can be up to 3) |
| comment_image3_url__c | URL of image supplied with comments (can be up to 3) |
| comment_image_url__c | URL of image supplied with comments (can be up to 3) |
| comment_text__c | Comment written by main fisher, if any |
| community__c | Community / Location of trip (value as per a record in Ablb_Community__c) |
| cost_bait__c | Total cost of bait for this trip |
| cost_food__c | Total cost of food used for this trip |
| cost_fuel__c | Total cost of fuel used for this trip  |
| cost_harbour_fee__c | Harbour fee charged for this trip (Optional) |
| cost_has__c | Did the fisher record costs for this trip? (yes/no) |
| cost_oil__c | Optional - Oil cost for trip |
| cost_other_amount__c | Optional - Miscellaneous costs for trip |
| cost_other_description__c | Optional - Description for miscellaneous costs |
| cost_transport__c | Optional - Transport cost for trip |
| CreatedById | Salesforce Field |
| CreatedDate | Salesforce Field |
| crew_list__c | List of crew members  |
| crew_number__c | Number of crew members on boat (including skipper) |
| current_direction__c | Optional - Ocean current direction |
| current_strength__c | Optional - Ocean current strength |
| device_id__c | ID / Serial Number of mobile device used to submit this trip |
| displayed_profit__c | Calculated field **!!!!! for debugging purposes only!! Don't generate stats/reporting from this record, there is a bug in form version v2_0 !!!!!**   Calculation of income (sale of species) minus costs for trip |
| flag_submitted_by_another_user__c | ** (currently not implemented) ** Was intended to flag logs submitted on behalf of someone else when person was not a Local Fisher Assistant (aka fisher_manager) |
| flag_submitted_by_non_proxy_approved_use__c | Not in use |
| form_id__c | UUID of odk form |
| form_language__c | Language setting used in odk form |
| form_version__c | Version of odk form |
| fuel_litres__c | Optional - Litres of fuel used during this trip |
| func_minutes_to_complete_form__c | ODK field - how long did it take to complete this form? Measured from first user interaction to form completion. ** This is a SalesForce calculated field - it is not calculated in the form itself ** |
| func_total_costs__c | Calculated field - Sum of all costs, if any  ** (Need to confirm whether implemented) This is a SalesForce calculated field - it is not calculated in the form itself **  |
| gps_acc__c | GPS location accuracy in metres|
| gps_alt_m__c | GPS altitude in metres |
| gps_lat__c | GPS latitude  |
| gps_lon__c | GPS longitude |
| gps_track_has__c | A GPS track was included in the trip log and is linked to this record. It can be found in Ablb_Gps_Track__c |
| Id | SalesForce ID |
| IsDeleted | Salesforce Field  |
| landing_site__c | Landing site (value as per a record in Ablb_Landing_Site__c) |
| lkup_boat_id__c | Salesforce lookup of boat, if used |
| lkup_community__c | Salesforce lookup of community |
| lkup_landing_site__c | Salesforce lookup of landing site |
| lkup_main_fisher_id__c | Salesforce lookup of main fisher (links to User object) |
| main_fisher_id__c | Abalobi ID of main fisher (abalobi_id__c on User object). Not a lookup!!! |
| Name | Salesforce Field |
| nonlinked_boat_name__c | Optional - Name of boat used for this trip, if applicable |
| nonlinked_boat_owner_manual__c | Optional - Name of boat owner, typed manually |
| nonlinked_boat_reg_num__c | Optional - Boat registration number |
| nonlinked_boat_reg_type__c | Optional - Boat registration type |
| nonlinked_boat_type__c | Optional - Boat type |
| no_catch_reason__c | If there was no catch, specify a reason |
| no_catch_target_species_list__c | If there was no catch, what species were you trying to catch? Space separated list |
| no_catch_target_species_other__c | Manually specified species (If a target species is not on the prepopulated list) |
| no_trip_reason_other__c | Optional - Reason for trip cancellation, specified by fisher |
| no_trip_reason__c | Optional - Reason for trip cancellation, selected from list (value as per a record in Ablb_No_Trip_Reason__c) |
| num_boats_local__c | Number of local boats spotted during trip |
| num_boats_outside_ski__c | Number of non-local Ski-boats spotted during trip |
| num_boats_sport__c | Number of non-local recreational powerboats spotted during trip |
| num_children_expected__c | Number of catch records attached to this trip in odk |
| num_children_in_sf__c | Number of Ablb_Fisher_Catch__c records linked to this trip. Should be the same as num_children_expected__c |
| num_irp_linked__c | Number of IRP licences applicable to the species caught on this trip |
| odk_date__c | ODK Field - Phone date when log was filled in. Not necessarily the date of the trip (see trip_date__c) |
| odk_form_end_time__c | ODK Field - Form start time |
| odk_form_start_time__c | ODK Field - Form end time |
| odk_phonenumber__c | ODK Field |
| odk_uuid__c | ODK Field - Form UUID |
| permit_list_boat__c | (Space separated) List of single fisher's permits applicable to this trip when all_or_self_only__c is for self only |
| permit_list_self__c | (Space separated) List of mulitple fishers' permits applicable to this trip when all_or_self_only__c is for whole boat |
| rollup_sum_catch_income__c | SalesForce roll-up summary of income generated by sales of species, as per linked Ablb_Fisher_Catch__c records |
| sea_condition__c | Sea condition during trip |
| shore_spots__c | If a shore-trip, what spots were species harvested at |
| shore_type__c | What type of shore trip was this (estuarine or shore-line) |
| SystemModstamp | Salesforce Field |
| trip_date__c | Actual date of trip (may be different from date recorded in odk - odk_date__c) |
| trip_end_time__c | Trip end time as reported by fisher |
| trip_has__c | Did trip occur? yes / no |
| trip_start_time__c | Trip start time as reported by fisher |
| trip_today_or_prev__c | Did this trip happen today, or on a previous day? |
| trip_type__c | Boat fishing trip or a shore fishing/harvesting trip? |
| user_id__c | Username of User submitting this form in odk |
| weather__c | Weather, selected from list |
| wind_direction__c | Wind direction, selected from list |
| wind_strength__c | Wind strength, selected from list |

### Undocumented Fields

| Field Name | Field Description |
|:-----------|:------------------|

