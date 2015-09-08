Data within Salesforce can be edited manually, but for a batch job this can become time-consuming. Deletion of records can also only be done one record at a time.

# Data Loader
* SalesForce has an **Apex Data Loader** which can be downloaded to your PC.
* Find it under **Setup -> Data Management -> Data Loader**
* Use it to:
  * Insert data - add new records, e.g. add dummy data for testing reports, or restore old data
  * Update data - modify existing records
  * Upsert data - insert new and modify existing
  * Delete data - delete records. Note that this is permanent!
  * Export data - make backups of all or selected data

## Useful Info
* First run an export of data from the tables you want to add data to. This will give you csv files that already have the correct headings. Modify these with the data you want to insert/modify/delete.
* On the **Mapping** step, select **Create or Edit a Map**, and then **Auto-Match Fields to Columns**. This can save much time manually matching the columns

## Deleting data
### Ripple-effect
* Note that deleting a parent record in a Master-Detail record should automatically delete the children(Detail) records