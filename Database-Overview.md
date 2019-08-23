# Database Overview

The Abalobi production database in SalesForce uses a number of tables
and fields, with complex relationships between them.

This page will serve as a summary of the most important tables, fields,
and how best to use them.

> Note: If you are looking for a full list of all tables, you will find
that
[here](Database-FullTableList).

# User info
| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Registration__c](Database-Ablb_Registration) | Single registration records, each (currently) requiring manual approval before users are created. |
| [Ablb_Boat__c](Database-Ablb_Boat) | List of all boats registered with Abalobi via the registration app. A unique id links these to a particular User |
| [Ablb_User__c](Database-Ablb_User__c) | List of all users registered on the Abalobi System. |
| [User](Database-User) | **DEPRECATED - See Ablb_User__c** <br /> <br />User information, mostly copied from the relevant Ablb_Registration__c record. |

# Trip Logs

| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Fisher_Catch__c](Database-Ablb_Fisher_Catch) | Single catch records, each containing a single species. Each catch belongs to a trip record.
| [Ablb_Fisher_Trip__c](Database-Ablb_Fisher_Trip) | Single trip records, each potentially corresponding to multiple Ablb_Fisher_Catch__c records. Has date of trip, community, main fisher etc.
| Ablb_Gps_Track__c | GPS track corresponding to a trip (where available) |
| Ablb_Product_Item | Single product item records.  Each item belongs to a product log |
| Ablb_Product_Log | A container record for one or more product items records (Ablb_Product_Item) that has been submitted|

# Co-operatives info

| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Co_op__c](Database-Ablb_Co_op) | List of all fisher co-operatives registered with Abalobi via the registration app. |
| Ablb_Co_op_membership__c | Records linking fishers to their co-ops |

# Constant Tables

These are tables that contain information that will not change often -
their names are self-explanatory.
Many of these tables are used to populate choice-lists in the Fisher Logbook and other apps (e.g. bait types)

| Table Name | Table Description |
|:---------|:----------|
| [Ablb_Community__c](Database-Ablb_Community) | List of all communities where Abalobi is used. Updated manually. Contains GPS co-ordinates and descriptin of community. Each community may have several landing sites |
| [Ablb_Species__c](Database-Ablb_Species) | List of all species types. Each record contains regions where species is found, as well as a link to an image + other miscellaneous info |
| Ablb_Bait_Types__c | List of possible baits that can be used to catch fish together with its English and Afrikaans name |
| Ablb_Catch_Method__c | List of possible catch methods that can be used to catch fish. These methods have English and Afrikaans name as well as region it is used in |
| Ablb_Landing_Site__c | List of sites where fish and other species are landed (offloaded). Each landing site is linked to a specific community (Ablb_Community__c) |
| Ablb_No_Trip_Reason__c | List of reasons why the fisherman didn't go out to fish |
| Ablb_User_Type__c | Defines types of user (e.g. fisher / fisher manager / monitor etc.) |
| Ablb_Global_Var__c | Serves as a key-value store for variables that should be known globally |
| Ablb_Monitor_Role__c | |
| Ablb_Products | Defines what a product is with names, weights as well as a product image |
| Ablb_User_Roles | Defines roles that can be assigned to a single fisher |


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
| [Ablb_Monitor_Catch__c](Database-Ablb_Monitor_Catch__c) | |
| [Ablb_Monitor_Day__c](Database-Ablb_Monitor_Day__c) | |
| [Ablb_Monitor_Sample__c](Database-Ablb_Monitor_Sample__c) | |
| [Ablb_Monitor_Trip__c](Database-Ablb_Monitor_Trip__c) | |

# Marketplace Tables

These are tables used by the marketplace part of the system.

| Table Name | Table Description |
|:---------|:----------|
| Ablb_Batch_Tags__c | Connects one or more catch tags to a batch of fish |
