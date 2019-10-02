# Database Overview

The Abalobi production database uses a number of linked tables.

This page is a summary of the most important tables.

**Note to developers:**
A full list of all tables and field details can be found on the private wiki (see link in sidebar).

The MySQL database table and field descriptions have been put into the `column_comment` / `column_comment` fields in MySQL.
This allows us to script creation of our Table documentation, sparing us from manually updating these wiki pages regularly.

The document generation script is available [here.](https://github.com/AbalobiSA/mysql-markdown-doc-generator)

Table comments are limited to 60 chars. Column comments are 1024 chars.
Comments should be added from MySQL Workbench. Please don't use your own ALTER TABLE commands - Workbench takes care of deleting/re-creating keys where necessary. 


# Tables overview

## User info
| Table Name |
|:---------|
| Ablb_Registration__c | 
| Ablb_Boat__c |
| Ablb_User__c |
| User | 

## Trip Logs

| Table Name |
|:---------|
| Ablb_Fisher_Catch__c |
| Ablb_Fisher_Trip__c | 
| Ablb_Gps_Track__c | 
| Ablb_Product_Item | 
| Ablb_Product_Log | 

## Co-operatives info

| Table Name | 
|:---------|
| Ablb_Co_op__c | 
| Ablb_Co_op_membership__c | 

# Constant Tables

These are tables that contain information that will not change often -
their names are self-explanatory.
Many of these tables are used to populate choice-lists in the Fisher Logbook and other apps (e.g. bait types)

| Table Name | 
|:---------|
| Ablb_Community__c | 
| Ablb_Species__c | 
| Ablb_Bait_Types__c | 
| Ablb_Catch_Method__c | 
| Ablb_Landing_Site__c | 
| Ablb_No_Trip_Reason__c |
| Ablb_User_Type__c | 
| Ablb_Global_Var__c | 
| Ablb_Monitor_Role__c | 
| Ablb_Products | 
| Ablb_User_Roles | 


## Monitor Tables
These are tables used by the Abalobi Data Monitoring system. They are not part
of the open-source scope of the Abalobi project.

| Table Name | 
|:---------|
| Ablb_Monitor_Catch__c | 
| Ablb_Monitor_Day__c | 
| Ablb_Monitor_Sample__c| 
| Ablb_Monitor_Trip__c| 

## Marketplace Tables
These are tables used by the marketplace part of the system.

| Table Name | 
|:---------|
| Ablb_Batch_Tags__c | 

----------