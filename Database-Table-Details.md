# Contents:
- [Ablb_AIS_Data](#ablb_ais_data)
- [Ablb_Bait_Types__c](#ablb_bait_types__c)
- [Ablb_Batch_Tags__c](#ablb_batch_tags__c)
- [Ablb_Boat__c](#ablb_boat__c)
- [Ablb_Catch_Method__c](#ablb_catch_method__c)
- [Ablb_Community__c](#ablb_community__c)
- [Ablb_Fisher_Catch__c](#ablb_fisher_catch__c)
- [Ablb_Fisher_Trip__c](#ablb_fisher_trip__c)
- [Ablb_FreshdeskSlackConnection](#ablb_freshdeskslackconnection)
- [Ablb_Global_Var__c](#ablb_global_var__c)
- [Ablb_H2C_Info__c](#ablb_h2c_info__c)
- [Ablb_Landing_Site__c](#ablb_landing_site__c)
- [Ablb_Monitor_Catch__c](#ablb_monitor_catch__c)
- [Ablb_Monitor_Day__c](#ablb_monitor_day__c)
- [Ablb_Monitor_Role__c](#ablb_monitor_role__c)
- [Ablb_Monitor_Sample__c](#ablb_monitor_sample__c)
- [Ablb_Monitor_Trip__c](#ablb_monitor_trip__c)
- [Ablb_No_Trip_Reason__c](#ablb_no_trip_reason__c)
- [Ablb_Product_Item](#ablb_product_item)
- [Ablb_Product_Log](#ablb_product_log)
- [Ablb_Products](#ablb_products)
- [Ablb_Registration__c](#ablb_registration__c)
- [Ablb_Share_Rule__c](#ablb_share_rule__c)
- [Ablb_Species__c](#ablb_species__c)
- [Ablb_User__c](#ablb_user__c)
- [Ablb_User_Roles](#ablb_user_roles)
- [Ablb_User_Type__c](#ablb_user_type__c)
- [Monitor_Raw_Submissions](#monitor_raw_submissions)

# Tables:

## Ablb_AIS_Data
GPS tracks from VMS devices currently imported daily from Exact Earth



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| callsign | varchar(80) | null |  |
| cog | float(10,5) | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| destination | varchar(80) | null |  |
| draught | varchar(80) | null |  |
| dt_pos_utc | timestamp | null |  |
| dt_static_utc | timestamp | null |  |
| eeid | bigint(20) unsigned | null |  |
| eta | timestamp | null |  |
| FID | varchar(40) | null |  |
| flag_code | int(10) unsigned | null |  |
| flag_country | varchar(80) | null |  |
| from_latitude | float(10,8) | null |  |
| from_longitude | float(10,8) | null |  |
| heading | float(10,5) | null |  |
| imo | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| latitude | float(10,8) | null |  |
| length | int(10) unsigned | null |  |
| longitude | float(10,8) | null |  |
| mmsi | int(10) unsigned | null | Unique international identifier for the tracking device, used for AIS devices |
| nav_status | varchar(40) | null |  |
| nav_status_code | int(10) unsigned | null |  |
| rot | float(10,5) | null |  |
| segment | varchar(100) | null |  |
| sog | float(10,5) | null |  |
| source | varchar(10) | null |  |
| ts_pos_utc | varchar(15) | null |  |
| ts_static_utc | varchar(15) | null |  |
| vessel_class | char(2) | null |  |
| vessel_name | varchar(80) | null |  |
| vessel_type | varchar(40) | null |  |
| vessel_type_cargo | varchar(80) | null |  |
| vessel_type_code | int(10) unsigned | null |  |
| width | int(10) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Bait_Types__c
List of possible baits that can be used to catch fish



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| name_afr__c | varchar(80) | null | Label for displaying to users (Afrikaans) |
| name_eng__c | varchar(80) | null | Label for displaying to users (English) |
| name_xh__c | varchar(80) | null | Label for displaying to users (Xhosa) |
| unique_ext_id__c | varchar(80) | null | Unique human-readable identifier used across ABALOBI applications. |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Batch_Tags__c
Links one or more catch tags to a batch/listing of fish



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| code_multiple_catch_tags__c | text | null | One or more catch tags of catch assigned to the listing. Space-separated. |
| code_single_batch__c | varchar(80) | null | Batch tag of listing to which catches are assigned |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Boat__c
(Not in use) List of all boats registered with Abalobi via the registration app. See unique boat_id__c on Ablb_User__c



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| date_registered_on_abalobi__c | date | null | Date boat was registered on ABALOBI. yyyy-mm-dd |
| date_registration_expires__c | date | null | Date boat registration licence expires. yyyy-mm-dd |
| DEPRECATED_lkup_owner_id__c | varchar(18) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| display_name__c | varchar(120) | null | Name of boat |
| engine_capacity_total__c | double(12,2) | null | Boat engine capacity (units specified in engine_capacity_units__c) |
| engine_capacity_units__c | varchar(20) | null | Measurement unit for boat engine capacity (cc or hp) |
| id | int(10) unsigned | null | Unique record ID |
| image_url__c | text | null | URL for image of this boat |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| length_m__c | double(5,2) | null | Length of boat in metres |
| num_engines__c | double(2,0) | null | Number of engines on boat |
| owner_other__c | varchar(120) | null |  |
| registration_number__c | varchar(120) | null | Boat licence registration number |
| type__c | varchar(120) | null | Boat type (can be bakkie, chukkie, speedboat) |
| unique_ext_id__c | varchar(80) | null | Unique Abalobi ID of boat, used to lookup boat records from the User table |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Catch_Method__c
List of possible catch methods that can be used to catch fish. These methods have English and Afrikaans name as well as region it is used in



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| description__c | text | null |  |
| id | int(10) unsigned | null |  |
| image_file__c | varchar(100) | null |  |
| image_url__c | varchar(255) | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| Name | varchar(80) | null |  |
| name_afr__c | varchar(80) | null |  |
| name_eng__c | varchar(80) | null |  |
| name_xh__c | varchar(80) | null |  |
| region__c | varchar(255) | west_coast eastern_cape kwazulunatal namibia seychelles |  |
| trip_type__c | varchar(40) | null |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Community__c
List of all communities where Abalobi is used. Updated manually. Contains GPS co-ordinates and description of community. Each community may have several landing sites



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| comments__c | text | null | Comments written by Abalobi Admins for internal use |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| daff_prefix__c | varchar(20) | null | (Not used yet) Community prefix used by DAFF (now DEFF) |
| DEPRECATED_Name | varchar(80) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| gps_alt_m__c | double(7,2) | null | GPS Altitude |
| gps_lat__c | double(11,7) | null | GPS Latitude - used for HookToCook page |
| gps_lon__c | double(11,7) | null | GPS Longitude - used for HookToCook page |
| id | int(10) unsigned | null |  |
| image_url__c | text | null | URL for photo of this community - used for HookToCook page |
| isSupportedCommunity | varchar(45) | false | Indicates whether this community is actively engaged and supported by ABALOBI staff. Used to decide what text message to send new users who register for this community. |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| name_afr__c | varchar(120) | null | Label for displaying to users (Afrikaans) |
| name_eng__c | varchar(120) | null | Label for displaying to users (English) |
| province_abbreviation__c | varchar(40) | null | Abbreviation of community province. WC = Western Cape etc. NAM=Namibia, SEY=Seychelles |
| region__c | varchar(255) | null | Species region where the community is located. Used in apps to filter species displayed in lists. See corresponding column on Ablb_Species__c. |
| unique_ext_id__c | varchar(80) | null | Unique human-readable identifier. Do not modify! |
| uuid | bigint(20) unsigned | null |  |
| whatsapp_group_url__c | varchar(100) | null | The invite link to the WhatsApp group associated to this community |

[^Back to top^](#contents)


## Ablb_Fisher_Catch__c
Catch records, each containing a single species. Each catch belongs to a parent Ablb_Fisher_Trip__c record, linked via the parent_trip__c field.



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| alloc_coop_crates__c | double(7,2) | null | Number of crates (if any) allocated to be sold to the fisher's co-operative |
| alloc_coop_number__c | double(7,2) | null | Number of individual items (number of fish/shellfish) (if any) allocated to be sold to the fisher's co-operative |
| alloc_coop_weight_kg__c | double(10,5) | null | Total weight (if any) of the species allocated to be sold to the fisher's co-operative |
| alloc_mplace_number | double(7,2) | null |  |
| alloc_mplace_weight_kg | double(10,5) | null |  |
| alloc_self_crates__c | double(7,2) | null | Number of crates (if any) kept by the fisher |
| alloc_self_number__c | double(7,2) | null | Number of individual items (number of fish/shellfish) (if any) kept by the fisher |
| alloc_self_weight_kg__c | double(10,5) | null | Total weight (if any) of the species kept by the fisher |
| alloc_sold_crates__c | double(7,2) | null | Number of crates (if any) sold by the fisher to a third party |
| alloc_sold_number__c | double(7,2) | null | Number of individual items (number of fish/shellfish) (if any) sold by the fisher to a third party |
| alloc_sold_weight_kg__c | double(10,5) | null | Total weight (if any) of the species sold by the fisher to a third party |
| bait_used_other__c | varchar(50) | null | Bait used for this specific catch (typed in manually) |
| bait_used__c | int(10) unsigned | null | Bait used for this specific catch (chosen from a list - see Ablb_Bait_Types__c) |
| catch_qr_tag__c | text | null | Traceability URL from scanned QR code attached to catch. Can have multiple space-separated values |
| coop_price_for_total_batch__c | double(8,2) | null | Price fisher received from co-operative for the total batch |
| coop_price_per_crate__c | double(8,2) | null | Price fisher received from co-operative per crate |
| coop_price_per_item__c | double(8,2) | null | Price fisher received from co-operative per item |
| coop_price_per_kg__c | double(8,2) | null | Price fisher received from co-operative per kg |
| coop_price_type__c | varchar(20) | null | Price type model. This can be either "kg", "item", "crate" or "batch". Only the corresponding coop_price_per_* field should be considered valid data. |
| CreatedDate | timestamp | CURRENT_TIMESTAMP | Date this record was created in the database |
| DEPRECATED_bait_used__c | varchar(18) | null | Deprecated field - see bait_used__c |
| DEPRECATED_parent_trip__c | varchar(18) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| DEPRECATED_species__c | varchar(18) | null |  |
| func_income__c | double(18,2) | null |  |
| has_qr_tag__c | varchar(10) | null |  |
| id | int(10) unsigned | null | Unique record id in this table |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| mplace_price_for_total_batch | double(8,2) | null |  |
| mplace_price_per_item | double(8,2) | null | Price type model. This can be either "kg", "item", "crate" or "batch" |
| mplace_price_per_kg | double(8,2) | null |  |
| mplace_price_type__c | varchar(20) | null |  |
| num_crates__c | double(7,2) | null | Total number of crates in the catch (normally empty except for wcrlobster) |
| num_items__c | double(7,2) | null | Total number of individual items (number of fish/shellfish) in the catch (can be empty) |
| num_qr_tags__c | double(18,0) | null |  |
| odk_parent_uuid__c | varchar(80) | null | ODK (or similar) unique ID string of the parent trip record |
| other_price_for_total_batch__c | double(8,2) | null | Price total batch will be sold for to a third party |
| other_price_per_crate__c | double(8,2) | null | Price per crate (if any) for crates that will be sold by the fisher to a third party |
| other_price_per_item__c | double(8,2) | null |  Price per item (if any) that will be sold by the fisher to a third party |
| other_price_per_kg__c | double(8,2) | null | Price per kilogram (if any) of items that will be sold to a third party |
| other_price_type__c | varchar(20) | null | Price type model. This can be either "kg", "item", "crate" or "batch" |
| parent_trip__c | int(10) unsigned | null | Unique ID of the parent Ablb_Trip__c record - allows linking to trip information in queries |
| species_other__c | varchar(50) | null | Species this catch information pertains to (should be single species, typed in manually) |
| species__c | int(10) unsigned | null | Species this catch information pertains to (single value only, chosen from list, corresponds to a value in Ablb_Species__c) |
| uuid | bigint(20) unsigned | null |  |
| weight_kg__c | double(10,5) | null | Total weight of catch of this species in kg (can be empty) |

[^Back to top^](#contents)


## Ablb_Fisher_Trip__c
Trip records, each potentially corresponding to multiple Ablb_Fisher_Catch__c records. Has date of trip, community, main fisher etc.



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| all_or_self_only__c | varchar(20) | null | Specifies whether the recorded catches are the total catch of the whole boat, or only of the fisher indicated (main_fisher_id__c). |
| boat_as_per_profile__c | varchar(20) | null | (Not currently in use)  Was this trip made on the boat indicated to the main fisher's profile? Values: yes, no . As at 2019-10: Field not reliable for accessing boat info - didn't have method of updating the boat info at the time this field was in use |
| boat_id__c | int(10) unsigned | null | (Not currently in use) Unique identifier linking to a boat in Ablb_Boat__c. Only populated if boat_as_per_profile__c is yes and there is a boat_id on the user. Missing in most cases. |
| boat_skipper_manual__c | varchar(120) | null | Name of boat skipper for this trip |
| catch_has__c | varchar(20) | null | Were species caught on this trip? (i.e. are there linked Ablb_Fisher_Catch__c records?) Values: yes, no |
| catch_method_list__c | varchar(255) | null | Catch method(s) used on this trip. Refer to table Ablb_Catch_Method__c |
| catch_specie_list__c | varchar(255) | null | Species caught on this trip. Space-delimited list. !!!!! For convenience only - should not be used for stats/reporting !!!!! - rather iterate over the linked Ablb_Fisher_Catch__c records. |
| comment_has__c | varchar(10) | null | Does this trip have a comment entered by the main fisher? Values: yes, no |
| comment_image2_url__c | text | null | URL of image 2 supplied with comments |
| comment_image3_url__c | text | null | URL of image 3 supplied with comments |
| comment_image_url__c | text | null | URL of image 1 supplied with comments |
| comment_text__c | varchar(255) | null | Comment written by main fisher |
| community_other | varchar(40) | null | Manually entered community where this trip took place (was not on list of communities) |
| community_other_has | bit(1) | b'0' |  |
| community__c | int(10) unsigned | null | Community / Location of trip (value as per a record in Ablb_Community__c) |
| cost_bait__c | double(7,2) | null | Total cost of bait for this trip |
| cost_crew__c | double(7,2) | null | Total cost of crew for the trip |
| cost_food__c | double(7,2) | null | Total cost of food used for this trip |
| cost_fuel__c | double(7,2) | null | Total cost of fuel used for this trip |
| cost_harbour_fee__c | double(7,2) | null | Harbour fee charged for this trip |
| cost_has__c | varchar(20) | null | Did the fisher record costs for this trip? (yes/no) |
| cost_oil__c | double(7,2) | null | Oil cost for trip |
| cost_other_amount__c | double(7,2) | null | Miscellaneous costs for trip |
| cost_other_description__c | varchar(255) | null | Description for miscellaneous costs |
| cost_transport__c | double(7,2) | null | Transport cost for trip |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| crew_list__c | text | null | List of crew members |
| crew_number__c | double(4,0) | null |  Number of crew members on boat (including skipper) |
| current_direction__c | varchar(20) | null | Ocean current direction |
| current_strength__c | varchar(20) | null | Ocean current strength |
| DEPRECATED_boat_id__c | varchar(80) | null |  |
| DEPRECATED_community__c | varchar(80) | null |  |
| DEPRECATED_landing_site__c | varchar(80) | null |  |
| DEPRECATED_lkup_boat_id__c | varchar(18) | null |  |
| DEPRECATED_lkup_community__c | varchar(18) | null |  |
| DEPRECATED_lkup_landing_site__c | varchar(18) | null |  |
| DEPRECATED_lkup_main_fisher_id__c | varchar(18) | null |  |
| DEPRECATED_main_fisher_id__c | varchar(80) | null |  |
| DEPRECATED_OwnerId | varchar(18) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| DEPRECATED_user_id__c | varchar(80) | null |  |
| device_id__c | varchar(80) | null | ID / Serial Number of mobile device used to submit this trip |
| displayed_profit__c | double(10,0) | null | (No longer used) Calculated field in ODK - for debugging purposes only!! Don't generate stats/reporting from this record, there was a bug in form version v2_0 !!   Calculation of income (sale of species) minus costs for trip |
| flag_submitted_by_another_user__c | varchar(10) | null | (Not in use)  Was intended to flag logs submitted on behalf of someone else when person was not a Local Fisher Assistant (aka fisher_manager) |
| flag_submitted_by_non_proxy_approved_use__c | varchar(10) | null | Not in use |
| form_id__c | varchar(80) | null | Originally ID of ODK form. Later used to indicate form version (in non-ODK fisher app submissions) but not always updated |
| form_language__c | varchar(20) | null | Language setting used in ODK form |
| form_version__c | varchar(50) | null | Originally version of ODK form. Later null (in non-ODK fisher app submissions) |
| fuel_litres__c | double(7,2) | null | Litres of fuel used during this trip - entered with fisher costs |
| func_minutes_to_complete_form__c | double(18,1) | null | (No longer used) How long did it take to complete this form in ODK? Measured from first user interaction to form completion. This was a SalesForce calculated field - it is not calculated in the form itself |
| func_total_costs__c | double(18,2) | null | (No longer used) Calculated field - Sum of all costs, if any  (Need to confirm whether implemented) This was a SalesForce calculated field - it is not calculated in the form itself |
| gps_acc__c | double(7,2) | null | GPS location accuracy in metres when completing the trip log |
| gps_alt_m__c | double(7,2) | null | GPS altitude in metres when completing the trip log |
| gps_lat__c | double(11,7) | null | GPS latitude recorded when completing the trip log |
| gps_lon__c | double(11,7) | null | GPS longitude recorded when completing the trip log |
| gps_track_has__c | varchar(10) | null | (Not in use) A GPS track was included in the trip log and is linked to this record. It can be found in Ablb_Gps_Track__c |
| id | int(10) unsigned | null |  |
| landing_site__c | int(10) unsigned | null | Landing site (refer to Ablb_Landing_Site__c) |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| main_fisher_id__c | int(10) unsigned | null | Database ID of main fisher (as per Ablb_User__c table). |
| media_files__c | text | null |  |
| mmsi | varchar(20) | null | MMSI number of VMS/tracking device |
| mmsi_has | varchar(20) | null | Has an MMSI number of VMS/tracking device |
| nonlinked_boat_name__c | varchar(80) | null | Name of boat used for this trip |
| nonlinked_boat_owner_manual__c | varchar(120) | null | Name of boat owner, typed manually |
| nonlinked_boat_reg_num__c | varchar(80) | null | Boat registration number |
| nonlinked_boat_reg_type__c | varchar(40) | null | Boat registration type |
| nonlinked_boat_type__c | varchar(40) | null | Boat type |
| no_catch_reason__c | varchar(255) | null | If there was no catch, specify a reason |
| no_catch_target_species_list__c | varchar(255) | null | If there was no catch, what species were you trying to catch? Space separated list |
| no_catch_target_species_other__c | varchar(255) | null | Manually specified species (If a target species is not on the prepopulated list) |
| no_trip_reason_other__c | varchar(255) | null | Reason for trip cancellation, specified by fisher |
| no_trip_reason__c | varchar(40) | null | Reason for trip cancellation, selected from list (value as per a record in Ablb_No_Trip_Reason__c) |
| num_boats_local__c | double(4,0) | null | (No longer used) Number of local boats spotted during trip |
| num_boats_outside_ski__c | double(4,0) | null | (No longer used) Number of non-local Ski-boats spotted during trip |
| num_boats_sport__c | double(4,0) | null | (No longer used) Number of non-local recreational powerboats spotted during trip |
| num_children_expected__c | double(3,0) | null | Number of catch records attached to this trip in ODK or fisher app - used for data validation |
| num_children_in_sf__c | double(18,0) | null | (No longer user) SalesForce calculated field - number of Ablb_Fisher_Catch__c records linked to this trip. Should be the same as num_children_expected__c |
| num_irp_linked__c | double(4,0) | null | Number of IRP (Interim Relief) licences applicable to the species caught on this trip |
| odk_date__c | datetime | null | ODK Field - Phone date when log was filled in. Not necessarily the date of the trip (see trip_date__c) |
| odk_form_end_time__c | datetime | null | ODK Field - Form end time |
| odk_form_start_time__c | datetime | null | ODK Field - Form end time |
| odk_phonenumber__c | varchar(30) | null | ODK Field - device phone number - usally blank |
| odk_uuid__c | varchar(80) | null | ODK Field - Unique form instance identifier |
| permit_list_boat__c | varchar(255) | null | (Space separated) List of single fisher's permits applicable to this trip when all_or_self_only__c is for self only |
| permit_list_self__c | varchar(255) | null | (Space separated) List of mulitple fishers' permits applicable to this trip when all_or_self_only__c is for whole boat |
| rollup_sum_catch_income__c | double(18,2) | null | (No longer used) SalesForce roll-up summary of income generated by sales of species, as per linked Ablb_Fisher_Catch__c records |
| sea_condition__c | varchar(20) | null | Sea condition during trip |
| shore_spots__c | varchar(150) | null | If a shore-trip, what spots were species harvested at |
| shore_type__c | varchar(40) | null |  Type of shore trip (estuarine or shoreline) |
| trip_date__c | date | null | Actual date of trip (may be different from date that the fisher actually completed the trip log - odk_date__c) |
| trip_end_on_same_day__c | varchar(20) | null | Did trip end on the same day as it started |
| trip_end_time__c | datetime | null | Trip end time as reported by fisher |
| trip_has__c | varchar(10) | null | Did a trip occur? yes / no |
| trip_length_days | int(10) unsigned | null | Length of trip in days |
| trip_start_time__c | datetime | null | Trip start time as reported by fisher |
| trip_today_or_prev__c | varchar(120) | null | Did this trip happen today, or on a previous day? |
| trip_type__c | varchar(20) | null | Boat fishing trip or a shore fishing/harvesting trip? Values: boat, shore |
| user_id__c | int(10) unsigned | null | Database ID of User submitting this form (as per Ablb_User__c table) |
| uuid | bigint(20) unsigned | null |  |
| vms_has | varchar(20) | null | Had an ABALOBI VMS/tracking device on this trip |
| weather__c | varchar(20) | null | Weather conditions on this day, selected from list |
| wind_direction__c | varchar(20) | null | Wind direction, selected from list |
| wind_strength__c | varchar(20) | null | Wind strength, selected from list |

[^Back to top^](#contents)


## Ablb_FreshdeskSlackConnection
Links Techairos FreshDesk tickets to ABALOBI Slack threads, for use by the Techairos Slack bot



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| slack_ts | varchar(45) | null |  |
| ticket_id | int(11) | null |  |

[^Back to top^](#contents)


## Ablb_Global_Var__c
Serves as a key-value store for variables that should be known globally



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| Name | varchar(80) | null | Key - variable name |
| uuid | bigint(20) unsigned | null |  |
| value__c | varchar(120) | null | Variable value |

[^Back to top^](#contents)


## Ablb_H2C_Info__c
Stores some semi-static Hook To Cook data, and marketplace welcome message. Single record only. At some point this should all be moved to Ablb_Global_Var__c and code refactored.



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | datetime | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| h2c_quote_1_name__c | varchar(200) | null |  |
| h2c_quote_1_pic__c | varchar(200) | null |  |
| h2c_quote_1__c | text | null |  |
| h2c_quote_2_name__c | varchar(200) | null |  |
| h2c_quote_2_pic__c | varchar(200) | null |  |
| h2c_quote_2__c | text | null |  |
| h2c_quote_3_name__c | varchar(200) | null |  |
| h2c_quote_3_pic__c | varchar(200) | null |  |
| h2c_quote_3__c | text | null |  |
| h2c_quote_4_name__c | varchar(200) | null |  |
| h2c_quote_4_pic__c | varchar(200) | null |  |
| h2c_quote_4__c | text | null |  |
| h2c_quote_5_name__c | varchar(200) | null |  |
| h2c_quote_5_pic__c | varchar(200) | null |  |
| h2c_quote_5__c | text | null |  |
| h2c_quote_6_name__c | varchar(200) | null |  |
| h2c_quote_6_pic__c | varchar(200) | null |  |
| h2c_quote_6__c | text | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| marketplace_motd__c | text | null | Marketplace message of the day |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Landing_Site__c
List of sites where fish and other species are landed (offloaded). Each landing site is linked to a specific community (Ablb_Community__c)



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| comments__c | varchar(255) | null | Comment / description of landing site (unsure whether this is used anywhere at present) |
| community_id__c | int(10) unsigned | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_lkup_community_id__c | varchar(18) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| DEPRECATED_sf_name | varchar(80) | null |  |
| gps_alt_m__c | double(7,2) | null | Altitude of landing site |
| gps_lat__c | double(11,7) | null | GPS Latitude of landing site |
| gps_lon__c | double(11,7) | null | GPS Longitude of landing site |
| id | int(10) unsigned | null |  |
| image_url__c | text | null | Link to cloud-hosted image for this landing site (unused at present) |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| name_afr__c | varchar(120) | null | Label for displaying to users (Afrikaans) |
| name_eng__c | varchar(120) | null | Label for displaying to users (English) |
| unique_ext_id__c | varchar(80) | null | Unique human-readable identifier used across ABALOBI applications |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Monitor_Catch__c
Monitor level 3 of 4 - Catch records, each containing a single species. Each catch belongs to a parent Ablb_Monitor_Trip__c record, linked via the parent_trip__c field.



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| bait_used_other__c | varchar(50) | null |  |
| bait_used__c | varchar(30) | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_lkup_species__c | varchar(18) | null |  |
| DEPRECATED_parent_trip__c | varchar(18) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| DEPRECATED_species__c | varchar(30) | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| num_children_expected__c | double(3,0) | null |  |
| num_crates__c | double(7,2) | null |  |
| num_items__c | double(7,2) | null |  |
| odk_parent_uuid__c | varchar(80) | null |  |
| odk_uuid__c | varchar(80) | null |  |
| parent_trip__c | int(10) unsigned | null |  |
| species_other__c | varchar(50) | null |  |
| species__c | int(10) unsigned | null |  |
| uuid | bigint(20) unsigned | null |  |
| weight_kg__c | double(10,5) | null |  |

[^Back to top^](#contents)


## Ablb_Monitor_Day__c
Monitor level 1 of 4 - Has date of log, community, monitor user



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| comment_has__c | varchar(10) | null |  |
| comment_image_url__c | text | null |  |
| comment_text__c | varchar(255) | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| day_date__c | date | null |  |
| DEPRECATED_landing_site__c | varchar(80) | null |  |
| DEPRECATED_lkup_landing_site__c | varchar(18) | null |  |
| DEPRECATED_lkup_monitor_id__c | varchar(18) | null |  |
| DEPRECATED_lkup_monitor_role__c | varchar(18) | null |  |
| DEPRECATED_monitor_id__c | varchar(80) | null |  |
| DEPRECATED_monitor_role__c | varchar(80) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| device_id__c | varchar(80) | null |  |
| flag_submitted_by_user_with_other_role__c | varchar(10) | null |  |
| form_id__c | varchar(80) | null |  |
| form_language__c | varchar(20) | null |  |
| form_version__c | varchar(50) | null |  |
| func_minutes_to_complete_form_c__c | double(18,1) | null |  |
| gps_acc_end__c | double(8,2) | null |  |
| gps_acc__c | double(8,2) | null |  |
| gps_alt_m__c | double(7,2) | null |  |
| gps_lat_end__c | double(11,7) | null |  |
| gps_lat__c | double(11,7) | null |  |
| gps_lon_end__c | double(11,7) | null |  |
| gps_lon__c | double(11,7) | null |  |
| id | int(10) unsigned | null |  |
| landing_site__c | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| monitor_id__c | int(10) unsigned | null |  |
| monitor_role__c | int(10) unsigned | null |  |
| monitor_team_ids__c | varchar(255) | null |  |
| num_boats_launched__c | double(4,0) | null |  |
| num_boats_local__c | double(4,0) | null |  |
| num_boats_outside_ski__c | double(4,0) | null |  |
| num_boats_sport__c | double(4,0) | null |  |
| num_children_expected__c | double(3,0) | null |  |
| num_skipped_fishers | int(11) | 0 |  |
| num_skipped_local_bakkies | int(11) | 0 |  |
| num_skipped_local_chukkies | int(11) | 0 |  |
| num_skipped_local_skiboats | int(11) | 0 |  |
| num_skipped_outside_bakkies | int(11) | 0 |  |
| num_skipped_outside_chukkies | int(11) | 0 |  |
| num_skipped_outside_skiboats | int(11) | 0 |  |
| odk_date__c | datetime | null |  |
| odk_form_end_time__c | datetime | null |  |
| odk_form_start_time__c | datetime | null |  |
| odk_uuid__c | varchar(80) | null |  |
| sea_condition__c | varchar(20) | null |  |
| shore_end_description__c | varchar(255) | null |  |
| shore_start_description__c | varchar(255) | null |  |
| time_work_start__c | datetime | null |  |
| time_work_stop__c | datetime | null |  |
| trip_type | varchar(10) | null |  |
| user_id__c | varchar(80) | null |  |
| uuid | bigint(20) unsigned | null |  |
| weather__c | varchar(20) | null |  |
| wind_direction__c | varchar(20) | null |  |
| wind_strength__c | varchar(20) | null |  |

[^Back to top^](#contents)


## Ablb_Monitor_Role__c
List of Monitor roles



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| display_name__c | varchar(80) | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| unique_ext_id__c | varchar(80) | null |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Monitor_Sample__c
Monitor level 4 of 4 - Each sample belongs to a parent Ablb_Monitor_Catch__c record, linked via the parent_catch__c field.



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_parent_catch__c | varchar(18) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| DEPRECATED_species__c | varchar(30) | null |  |
| gender__c | varchar(10) | null |  |
| has_eggs__c | varchar(10) | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| length_cm__c | double(7,2) | null |  |
| odk_parent_uuid__c | varchar(80) | null |  |
| odk_uuid__c | varchar(80) | null |  |
| parent_catch__c | int(10) unsigned | null |  |
| species_other__c | varchar(50) | null |  |
| species__c | int(10) unsigned | null |  |
| tag__c | varchar(50) | null |  |
| uuid | bigint(20) unsigned | null |  |
| weight_kg__c | double(10,5) | null |  |

[^Back to top^](#contents)


## Ablb_Monitor_Trip__c
Monitor level 2 of 4 - Trip records per boat/fisher. Has main fisher, boat details etc. Each trip belongs to a parent Ablb_Monitor_Day__c record, linked via the parent_day__c field.



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| boat_id_other__c | varchar(255) | null |  |
| boat_id__c | int(10) unsigned | null |  |
| boat_name__c | varchar(120) | null |  |
| boat_reg_number__c | varchar(80) | null |  |
| boat_role__c | varchar(40) | null |  |
| boat_type__c | varchar(40) | null |  |
| catch_has__c | varchar(10) | null |  |
| comment_has__c | varchar(10) | null |  |
| comment_image_url__c | text | null |  |
| comment_text__c | varchar(255) | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_boat_id__c | varchar(80) | null |  |
| DEPRECATED_lkup_boat_id__c | varchar(18) | null |  |
| DEPRECATED_lkup_main_fisher_id__c | varchar(18) | null |  |
| DEPRECATED_lkup_skipper_id__c | varchar(18) | null |  |
| DEPRECATED_main_fisher_id__c | varchar(80) | null |  |
| DEPRECATED_parent_day__c | varchar(18) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| DEPRECATED_skipper_id__c | varchar(80) | null |  |
| engine_capacity_units__c | varchar(10) | null |  |
| engine_capacity__c | double(8,2) | null |  |
| gear_types__c | varchar(255) | null |  |
| id | int(10) unsigned | null |  |
| irp_licences__c | text | null |  |
| is_local__c | varchar(20) | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| main_fisher_id__c | int(10) unsigned | null |  |
| main_fisher_other_gender__c | varchar(10) | null |  |
| main_fisher_other_permit_has__c | varchar(10) | null |  |
| main_fisher_other_permit_type__c | varchar(10) | null |  |
| main_fisher_other__c | varchar(100) | null |  |
| no_catch_reason_other__c | varchar(255) | null |  |
| no_catch_reason__c | varchar(20) | null |  |
| no_catch_target_species_list__c | varchar(255) | null |  |
| number_of_crew__c | double(4,0) | null |  |
| num_children_expected__c | double(3,0) | null |  |
| num_irp_licences__c | double(3,0) | null |  |
| odk_parent_uuid__c | varchar(80) | null |  |
| odk_uuid__c | varchar(80) | null |  |
| parent_day__c | int(10) unsigned | null |  |
| permit_has__c | varchar(20) | null |  |
| permit_num_non_irp__c | varchar(80) | null |  |
| permit_type__c | varchar(40) | null |  |
| shore_gps_acc__c | double(8,2) | null |  |
| shore_gps_alt_m__c | double(7,2) | null |  |
| shore_gps_lat__c | double(11,7) | null |  |
| shore_gps_lon__c | double(11,7) | null |  |
| skipper_id__c | int(10) unsigned | null |  |
| skipper_other__c | varchar(255) | null |  |
| trip_date__c | date | null |  |
| trip_type__c | varchar(20) | null |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_No_Trip_Reason__c
List of possible reasons why the fisherman didn't go out to fish



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| Name | varchar(80) | null | Unique human-readable identifier used across ABALOBI applications |
| name_afr__c | varchar(80) | null | Label for displaying to users (Afrikaans) |
| name_eng__c | varchar(80) | null | Label for displaying to users (English) |
| name_xh__c | varchar(80) | null | Label for displaying to users (isiXhosa) |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Product_Item
Similar to Ablb_Fisher_Catch__c.  Each record is linked to an Ablb_Product_Log.



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| cost_per_item | decimal(8,2) unsigned | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| currency_code | varchar(10) | null |  |
| expiry-date | datetime | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| num_items | int(11) | null |  |
| parent_product_log | int(10) unsigned | null |  |
| price_per_item | decimal(8,2) unsigned | null |  |
| price_type | varchar(20) | null |  |
| product | int(10) unsigned | null |  |
| product_qr_tag | text | null |  |
| source_parent_uuid | varchar(80) | null |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Product_Log
Similar to Ablb_Fisher_Trip__c, but for Products supplied for Marketplace. 



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| app_language | varchar(20) | null |  |
| app_version | varchar(50) | null |  |
| comment_has | varchar(10) | null |  |
| comment_text | varchar(255) | null |  |
| community | int(10) unsigned | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| gps_acc | double(7,2) | null |  |
| gps_alt_m | double(7,2) | null |  |
| gps_lat | double(11,7) | null |  |
| gps_lon | double(11,7) | null |  |
| helper_list | text | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| main_producer_id | int(10) unsigned | null |  |
| num_children_expected | double(3,0) | null |  |
| product_list | varchar(255) | null |  |
| source_date | datetime | null |  |
| source_device_id | varchar(80) | null |  |
| source_uuid | varchar(80) | null |  |
| supplied_to | varchar(40) | null |  |
| user_id | int(10) unsigned | null |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Products
List of products that can be supplied via ABALOBI Marketplace,  with weights, product image and other data



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| description | text | null | Description as shown on HookToCook |
| h2c_10char_short_name | varchar(10) | null | 10-character name that is shown on QR codes e-mailed to chefs buying from ABALOBI Marketplace. |
| id | int(10) unsigned | null |  |
| image_url | varchar(255) | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| name_afr | varchar(80) | null | Label for displaying to users (Afrikaans) |
| name_eng | varchar(80) | null | Label for displaying to users (English) |
| name_xh | varchar(80) | null | Label for displaying to users (isiXhosa) |
| region | varchar(255) | null | Currently unused. See Ablb_Species__c region field for intended/future use |
| unique_ext_id | varchar(80) | null | Unique human-readable identifier |
| unit_nett_weight_grams | int(8) unsigned | null |  |
| unit_total_weight_grams | int(8) unsigned | null |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Registration__c
Fisher/monitor user registration info. After approval (which is often automated) an Ablb_User__c record is created.



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| AA_admin_comments__c | text | null |  |
| AA_assigned_abalobi_id__c | varchar(80) | null |  |
| AA_assigned_username__c | varchar(120) | null |  |
| AA_dashboard_flag__c | varchar(15) | null |  |
| AA_has_been_processed__c | varchar(255) | Not yet |  |
| AA_have_sent_SMS__c | varchar(255) | null |  |
| AA_process_result__c | varchar(255) | null |  |
| app_version__c | varchar(120) | null |  |
| birth_date__c | date | null |  |
| boat_engine_cc__c | varchar(120) | null |  |
| boat_engine_hp__c | varchar(120) | null |  |
| boat_expDate__c | varchar(120) | null |  |
| boat_has_engine__c | varchar(120) | null |  |
| boat_name__c | varchar(250) | null |  |
| boat_other__c | varchar(120) | null |  |
| boat_own__c | varchar(120) | null |  |
| boat_reg__c | varchar(250) | null |  |
| boat_type__c | varchar(40) | null |  |
| cell_num_device__c | varchar(120) | null |  |
| cell_num_personal__c | varchar(20) | null |  |
| coop_admin_id__c | varchar(200) | null |  |
| coop_admin_name__c | varchar(120) | null |  |
| coop_admin_nickname__c | varchar(120) | null |  |
| coop_admin_surname__c | varchar(120) | null |  |
| co_op_name__c | varchar(255) | null |  |
| co_op_reg_num__c | varchar(120) | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| device_manufacturer__c | varchar(120) | null |  |
| device_model__c | varchar(120) | null |  |
| device_platform__c | varchar(120) | null |  |
| device_serial__c | varchar(120) | null |  |
| device_uuid__c | varchar(120) | null |  |
| device_version__c | varchar(80) | null |  |
| email_is_my_own__c | varchar(15) | null |  |
| email__c | varchar(120) | null |  |
| fisher_boat_type__c | varchar(120) | null |  |
| fisher_co_op_name__c | varchar(250) | null |  |
| fisher_in_co_op__c | varchar(120) | null |  |
| fishes_from_boat__c | varchar(20) | null |  |
| fishes_from_shore__c | varchar(20) | null |  |
| gender__c | varchar(20) | null |  |
| has_license_com_other__c | varchar(20) | null |  |
| has_license_com_tlf__c | varchar(20) | null |  |
| has_license_com_wcrl__c | varchar(20) | null |  |
| has_license_com__c | varchar(120) | null |  |
| has_license_irp__c | varchar(20) | null |  |
| has_license_recreational__c | varchar(20) | null |  |
| has_license_small_scale__c | varchar(20) | null |  |
| home_community_custom__c | varchar(250) | null |  |
| home_community__c | varchar(120) | null |  |
| id | int(10) unsigned | null |  |
| id_number__c | varchar(40) | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| licence_com_other_number__c | varchar(120) | null |  |
| licence_com_tlf_number__c | varchar(120) | null |  |
| licence_com_wcrl_number__c | varchar(120) | null |  |
| licence_irp_number__c | varchar(120) | null |  |
| licence_recreational_number__c | varchar(120) | null |  |
| name__c | varchar(120) | null |  |
| nickname__c | varchar(120) | null |  |
| permission_daff__c | varchar(20) | null |  |
| permission_local_assistant__c | varchar(20) | null |  |
| permit_manual | varchar(100) | null |  |
| photo_boat__c | text | null |  |
| photo_selfie__c | longtext | null |  |
| preferred_language__c | varchar(120) | null |  |
| surname__c | varchar(120) | null |  |
| usertype__c | varchar(40) | null |  |
| user_roles | varchar(45) | null |  |
| uuid | bigint(20) unsigned | null |  |
| uuid_timestamp__c | datetime | null |  |

[^Back to top^](#contents)


## Ablb_Share_Rule__c
Currently unused. Was used for managing data visibility to fisher managers (local fisher assistants)



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_fisher_id__c | varchar(80) | null |  |
| DEPRECATED_manager_id__c | varchar(80) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| fisher_id__c | int(10) unsigned | null |  |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| manager_id__c | int(10) unsigned | null |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_Species__c
List of all species types. Includes a description, regions where species are found, link to an image



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| Ablb_sassi_id__c | double(18,0) | null | ID Key of the species in the SASSI species information database |
| Ablb_Species_Writeup__c | text | null | Abalobi description of species displayed in HookToCook page |
| classification__c | varchar(80) | null | Values: linefish, other |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| h2c_10char_short_name__c | varchar(10) | null | 10-character name that is shown on QR codes e-mailed to chefs buying from ABALOBI Marketplace. |
| id | int(10) unsigned | null |  |
| image_file__c | varchar(80) | null | Name of the image file for this species, used in various apps. Be very careful when modifying this! |
| image_url__c | varchar(255) | null | Link to cloud-hosted image for this species |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| name_afr__c | varchar(80) | null | Label for displaying to users (Afrikaans) |
| name_eng__c | varchar(80) | null | Label for displaying to users (English) |
| name_xh__c | varchar(80) | null | Label for displaying to users (isiXhosa) |
| priority_shore__c | double(3,0) | null | Ranking priority for shore-based trip in logbook. Lower numbers are shown first in list. |
| priority__c | double(3,0) | null | Ranking priority for boat-based trip in logbook. Lower numbers are shown first in list. |
| region__c | varchar(255) | null | Coastal regions where the species occurs. Used in apps to filter species displayed in lists. Also present on Ablb_Community__c. |
| trip_type | varchar(40) | null | Types of trip on which this species can be caught. Multiple values are space-separated. Values: boat, shore, all   (all indicates both boat and shore). Used to filter species list in fisher logbook |
| unique_ext_id__c | varchar(80) | null | Unique human-readable identifier |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_User__c
Fisher/monitor user details



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| abalobi_id__c | varchar(140) | null | Algorithmically generated unique ID assigned to user. Typically firstname_surname. |
| abalobi_internal_comments__c | text | null | Comments about the user as recorded by ABALOBI staff |
| abalobi_nickname__c | varchar(60) | null | Nickname entered during registration - informal name fishers are typically known by in their communities |
| abalobi_role__c | varchar(100) | null | Not in use |
| abalobi_usertype__c | varchar(100) | null | As per Ablb_User_Type__c. Comma-separated if multiple usertypes are assigned. |
| abalobi_verified | tinyint(1) | 0 | Has had some level of interaction with an ABALOBI staff member to confirm they are a legitimate ABALOBI user |
| bank_account_number__c | varchar(20) | null | Bank details - account number - used for PeachPayments |
| bank_branch_code__c | varchar(20) | null | Bank details - branch code - used for PeachPayments |
| boat_id__c | int(10) unsigned | null | (Not in use) Abalobi ID of boats registered on the system. Typically includes the boat owner's first and last name, and looks like "boat_firstname_lastname" |
| CommunityNickname__c | varchar(100) | null | (Not in use) SalesForcefield |
| contact_mobile_num__c | varchar(30) | null | Primary mobile number for this user. May include the country code. Numbers without country code are South African. |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| date_of_birth__c | date | null | User's date of birth, yyyy-mm-dd. Sometimes defaults to '1970-01-01' if not supplied. |
| date_registered_on_abalobi__c | date | null | Date user was registered, yyyy-mm-dd |
| DEPRECATED_boat_id__c | varchar(120) | null |  |
| DEPRECATED_primary_community__c | varchar(120) | null |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| DEPRECATED_USER_Name | varchar(121) | null |  |
| DEPRECATED_USER_sf_id | varchar(191) | null |  |
| device_mobile_num__c | varchar(30) | null | (No longer used) Previously used to distinguish when multiple devices in use |
| email_is_my_own__c | varchar(20) | null | Does this email address belong to the user? true or false |
| Email__c | varchar(80) | null | User's email (if this ends in either a.b, a.ba, or abalobi.login, then user did not have an email address of their own at the time of signup.) |
| FirstName__c | varchar(60) | null | First name |
| gender__c | varchar(30) | null | Gender (male/female) |
| h2c_blurb__c | text | null | For HookToCook profile - bio/writeup of fisher |
| h2c_boat_description__c | text | null | For HookToCook profile - Boat description |
| h2c_cultural_perspectives_blurb__c | text | null | For HookToCook profile - Cultural perspectives writeup |
| h2c_pic_boat__c | varchar(200) | null | For HookToCook profile - boat picture url |
| h2c_pic_cultural_1__c | varchar(200) | null | For HookToCook profile - Cultural perspectives picture 1 url |
| h2c_pic_cultural_2__c | varchar(200) | null | For HookToCook profile - Cultural perspectives picture 2 url |
| h2c_pic_cultural_3__c | varchar(200) | null | For HookToCook profile - Cultural perspectives picture 3 url |
| h2c_pic_cultural_4__c | varchar(200) | null | For HookToCook profile - Cultural perspectives picture 4 url |
| h2c_pic_profile_2__c | varchar(200) | null |  |
| h2c_pic_profile__c | varchar(200) | null | For HookToCook profile - picture url |
| h2c_quote_1_name__c | varchar(200) | null | For HookToCook profile - Name to display with quote 1 |
| h2c_quote_1_pic__c | varchar(200) | null | For HookToCook profile - url of picture to display with quote 1 |
| h2c_quote_1__c | text | null | For HookToCook profile - Quote 1 |
| h2c_quote_2_name__c | varchar(200) | null | For HookToCook profile - Name to display with quote  |
| h2c_quote_2_pic__c | varchar(200) | null | For HookToCook profile - url of picture to display with quote 2 |
| h2c_quote_2__c | text | null | For HookToCook profile - Quote 2 |
| h2c_quote_3_name__c | varchar(200) | null | For HookToCook profile - Name to display with quote 3 |
| h2c_quote_3_pic__c | varchar(200) | null | For HookToCook profile - url of picture to display with quote 3 |
| h2c_quote_3__c | text | null | For HookToCook profile - Quote 3 |
| h2c_quote_4_name__c | varchar(200) | null | For HookToCook profile - Name to display with quote 4 |
| h2c_quote_4_pic__c | varchar(200) | null | For HookToCook profile - url of picture to display with quote 4 |
| h2c_quote_4__c | text | null | For HookToCook profile - Quote 4 |
| h2c_sms_prompt_name__c | varchar(200) | null | For HookToCook profile - Name to display with SMS prompt quote |
| h2c_sms_prompt__c | text | null | For HookToCook profile - Quote - what they want to tell person eating their seafood  |
| h2c_video_intro__c | text | null | For HookToCook profile - Video description |
| h2c_video_url__c | varchar(200) | null | For HookToCook profile - Video url |
| id | int(10) unsigned | null |  |
| id_number__c | varchar(40) | null | User's national ID Number |
| image_url__c | text | null | User's Abalobi profile picture URL |
| IsActive__c | tinyint(1) | null | Used to archive users (set to false) - prevents login without deleting user data |
| isMarketplaceActive | tinyint(1) | 0 | Has been indicated by an ABALOBI staff member as actively engaged in supplying fish to ABALOBI Marketplace. Can be used as a filter for bulk text-messages on Admin Panel. |
| isOnCommunityWhatsappGroup | tinyint(1) | 0 | User has accepted the invite to join the community Whatsapp Group |
| isOnMarketplaceWhatsappGroup | tinyint(1) | 0 | User has accepted the invite to join the Marketplace Whatsapp Group |
| Is_Landing_Site_Manager__c | varchar(10) | null | (No longer used) |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| LastName__c | varchar(60) | null | Last Name / Surname |
| last_login_app_version | varchar(40) | null | Fisher App version last used to login |
| last_login_time | datetime | null | Server time of last login of user from the Fisher App |
| Legacy_username__c | varchar(100) | null |  |
| managed_landing_site__c | varchar(254) | null | (No longer used) If this user manages a landing site, which site do they manage? Refer to Ablb_Landing_Site__c |
| Name__c | varchar(120) | null | (No longer used) Salesforce field |
| ODK_device_id__c | varchar(250) | null | (No longer used) UUID of device this user uses to log their catch, generated from ODK Collect |
| ODK_name_manual__c | varchar(250) | null | (No longer used) |
| ODK_name__c | varchar(250) | null | (No longer used) |
| permits | varchar(200) |  | Space-separated list of permit types the user has. |
| permits_other | varchar(100) |  | Description of permit type the user has that was not specified on the list of permit types. |
| preferred_language__c | varchar(100) | null | User's preferred language |
| primary_community__c | int(10) unsigned | null | User's primary fishing community - see Ablb_Community__c |
| share_data_with_daff__c | varchar(20) | null | Has this user allowed their information to be shared with DAFF? true/false |
| share_data_with_local_impl__c | varchar(20) | null | Has this user allowed their information to be shared with their ABALOBI local fishing assistant true/false |
| SMS_number__c | varchar(30) | null | (No longer used - see contact_mobile_num__c) |
| Username__c | varchar(120) | null | Username, used to login to fisher app. E-mail address format. Usually auto-generated and not an actual e-mail address |
| user_roles | varchar(45) | null | Roles that fisher has within small-scale fisheries. Space-separated list of ids from Ablb_User_Roles. |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_User_Roles
List of roles that can be assigned to a fisher



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| display_name_eng | varchar(80) | null | Label for displaying to users |
| id | int(10) unsigned | null |  |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Ablb_User_Type__c
List of ABALOBI user types (e.g. fisher / fisher manager / monitor etc.)



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| comments__c | varchar(255) | null |  |
| CreatedDate | timestamp | CURRENT_TIMESTAMP |  |
| DEPRECATED_sf_id | varchar(18) | null |  |
| display_name__c | varchar(80) | null | Label for displaying to users |
| id | int(10) unsigned | null |  |
| LastModifiedDate | timestamp | CURRENT_TIMESTAMP |  |
| Name | varchar(80) | null | Unique human-readable identifier used across ABALOBI applications |
| uuid | bigint(20) unsigned | null |  |

[^Back to top^](#contents)


## Monitor_Raw_Submissions
Raw monitor log data as received from Monitor app, before being mapped into the 4 linked Ablb_Monitor tables



| column_name | column_type | column_default | column_comment|
|:------------|:------------|:---------------|:--------------|
| data | varchar(8000) | null | Raw JSON data |
| form_uuid | varchar(80) | null | Unique record identifier |
| id | int(10) unsigned | null |  |
| monitor_id | int(10) unsigned | null | Monitor user (as per Ablb_User__c) |

[^Back to top^](#contents)




