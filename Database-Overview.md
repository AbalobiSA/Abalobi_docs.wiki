# Database Overview

The Abalobi production database uses a number of tables
and fields, with complex relationships between them.

This page will serve as a summary of the most important tables, fields,
and how best to use them.

> Note: If you are looking for a full list of all tables, you will find
that
[here](Database-FullTableList).

# Note to developers - please see [Table and field descriptions](#table-and-field-descriptions) section below


# Tables overview
The following is a grouping of the tables used for common purpose.
For a full table list and field descriptions, please see here **TBC**




# User info
| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Registration__c](Database-Ablb_Registration) | Fisher/monitor user registration info. After approval (which is often automated) an Ablb_User__c record is created. |
| [Ablb_Boat__c](Database-Ablb_Boat) | (Not in use) List of all boats registered with Abalobi via the registration app. A unique id links these to a particular User |
| [Ablb_User__c](Database-Ablb_User__c) | Fisher/monitor user details. |
| [User](Database-User) | DEPRECATED - See Ablb_User__c. |

# Trip Logs

| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Fisher_Catch__c](Database-Ablb_Fisher_Catch) | Catch records, each containing a single species. Each catch belongs to a parent Ablb_Fisher_Trip__c record, linked via the parent_trip__c field.
| [Ablb_Fisher_Trip__c](Database-Ablb_Fisher_Trip) | Trip records, each potentially corresponding to multiple Ablb_Fisher_Catch__c records. Has date of trip, community, main fisher etc.
| Ablb_Gps_Track__c | GPS track corresponding to a trip (where available) |
| Ablb_Product_Item | Similar to Ablb_Fisher_Catch__c.  Each record is linked to an Ablb_Product_Log. |
| Ablb_Product_Log | Similar to Ablb_Fisher_Trip__c, but for Products supplied for Marketplace. |

# Co-operatives info

| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Co_op__c](Database-Ablb_Co_op) | (Not in use) List of all fisher co-operatives registered with Abalobi via the registration app. |
| Ablb_Co_op_membership__c | (Not in use) Records linking fishers to their co-ops |

# Constant Tables

These are tables that contain information that will not change often -
their names are self-explanatory.
Many of these tables are used to populate choice-lists in the Fisher Logbook and other apps (e.g. bait types)

| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Community__c](Database-Ablb_Community) | List of all communities where Abalobi is used. Updated manually. Contains GPS co-ordinates and description of community. Each community may have several landing sites |
| [Ablb_Species__c](Database-Ablb_Species) | List of all species types. Each record contains regions where species is found, as well as a link to an image + other miscellaneous info |
| Ablb_Bait_Types__c | List of possible baits that can be used to catch fish, with its English and Afrikaans name |
| Ablb_Catch_Method__c | List of possible catch methods that can be used to catch fish. These methods have English and Afrikaans name as well as region it is used in |
| Ablb_Landing_Site__c | List of sites where fish and other species are landed (offloaded). Each landing site is linked to a specific community (Ablb_Community__c) |
| Ablb_No_Trip_Reason__c | List of possible reasons why the fisherman didn't go out to fish |
| Ablb_User_Type__c | List of ABALOBI user types (e.g. fisher / fisher manager / monitor etc.) |
| Ablb_Global_Var__c | Serves as a key-value store for variables that should be known globally |
| Ablb_Monitor_Role__c | List of Monitor roles |
| Ablb_Products | List of products with names, weights and product image |
| Ablb_User_Roles | List of roles that can be assigned to a fisher |


# Group data sharing

**Note: Currently unused - sharing is managed via SalesForce PublicGroups and sharing rules**

| Table Name | Table Description |
|:---------|:----------|
| Ablb_Group__c | |
| Ablb_Group_membership__c | |

# Monitor Tables

These are tables used by the Abalobi Data Monitoring system. They are not part
of the open-source scope of the Abalobi project.

| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Monitor_Catch__c](Database-Ablb_Monitor_Catch__c) | Monitor level 3 of 4 - Catch records, each containing a single species. Each catch belongs to a parent Ablb_Monitor_Trip__c record, linked via the parent_trip__c field. |
| [Ablb_Monitor_Day__c](Database-Ablb_Monitor_Day__c) | Monitor level 1 of 4 - Has date of log, community, monitor user |
| [Ablb_Monitor_Sample__c](Database-Ablb_Monitor_Sample__c) | Monitor level 4 of 4 - Each sample belongs to a parent Ablb_Monitor_Catch__c record, linked via the parent_catch__c field.|
| [Ablb_Monitor_Trip__c](Database-Ablb_Monitor_Trip__c) | Monitor level 2 of 4 - Trip records per boat/fisher. Has main fisher, boat details etc. Each trip belongs to a parent Ablb_Monitor_Day__c record, linked via the parent_day__c field.|

# Marketplace Tables

These are tables used by the marketplace part of the system.

| Table Name | Table Description |
|:---------|:----------|
| Ablb_Batch_Tags__c | Assigns one or more catch tags to a batch/listing of fish |

# Table and field descriptions:
We are busy moving database field descriptions into the `column_comment` field in MySQL.
This allows us to script creation of our Table documentation, sparing us from manually updating these wiki pages regularly.

The document generation script is available at: **TBC**

Table descriptions can be queried using:
```
SELECT table_comment FROM INFORMATION_SCHEMA.TABLES   WHERE table_schema='<INSERT_SCHEMA_NAME>' AND table_name='<INSERT_TABLE_NAME>';
```
Field descriptions be queried using one of:
```
SHOW FULL COLUMNS from <INSERT_TABLE_NAME>;
```
OR
```
select `column_name`, `column_type`, `column_default`, `column_comment` from `information_schema`.`COLUMNS` where `table_name` = '<INSERT_TABLE_NAME>' and `table_schema` = '<INSERT_SCHEMA_NAME>';
```

Note: Table comments are limited to 60 chars. Column comments are 1024 chars.
Comments can be added from MySQL Workbench, or by using the ALTER TABLE function (not recommended...)
