# Database Overview

The Abalobi production database in SalesForce uses a number of tables
and fields, with complex relationships between them.

This page will server as a summary of the most important tables, fields,
and how best to use them.

> Note: If you are looking for a full list of all tables, you will find
that
[here](Database-FullTableList).

# Main Tables

All tables in the main list are our most commonly used tables which
are updated on a regular basis.

| Table Name | Table Description |
|:---------|:----------|
| Ablb_Fisher_Catch__c | Single catch records, each containing a single species. Each catch belongs to a trip record.
| Ablb_Fisher_Trip__c | Single trip records, each containing potentially multiple catches.
| Ablb_Registration__c | Single registration records, each requiring manual approval before users are created.
| User | Main User object, created from processed registrations in the Ablb_Registration__c table.
| Ablb_Gps_Track__c |
| Ablb_Group__c |
| Ablb_Group_membership__c |

# Constant Tables

These are tables that contain information that will not change often

- Ablb_Bait_Types__c
- Ablb_Boat__c
- Ablb_Catch_Method__c
- Ablb_Co_op__c
- Ablb_Co_op_membership__c
- Ablb_Community__c
- Ablb_Landing_Site__c
- Ablb_No_Trip_Reason__c
- Ablb_Species__c
- Ablb_User_Type__c
- Ablb_Global_Var__c

# Monitor Tables

- Ablb_Monitor_Catch__c
- Ablb_Monitor_Day__c
- Ablb_Monitor_Role__c
- Ablb_Monitor_Sample__c
- Ablb_Monitor_Trip__c
