[Current for rev200 of the tools as at 2016-05-17]

***

Note (from ODK site): We recommend unzipping and **creating a new ODK Application Designer directory for each new set of ODK Survey forms** and ODK Tables files that are not intended to be deployed as a cohesive unit. 

***
* Open the App Designer:
 * Open cmd window in /app-designer/ folder  (should have a shortcut)
 * Run:  grunt
 * Should open designer in Chrome
* Create an xlsx form, and specify tableID
* Open cmd window in /app-designer/ folder  (should have a shortcut)
 * Run:          grunt addtable:<tableId>
 * There should now be a folder app/config/tables/<tableID>
 * In file browser, create folder app/config/tables/<tableID>/forms/<FormID>
  * In most cases tableID == FormID
* Drag and drop xlsx form into AppDesigner XLSX converter 
* Save (3 files output):
 *  app/config/tables/<tableID>/forms/<FormID>/ formDef.json
 * app/config/tables/<tableID>/definition.csv   (might only be needed for Tables)
 * app/config/tables/<tableID>/properties.csv   (might only be needed for Tables)
* edit:    app/config/assets/framework/forms/framework/framework.xlsx
 * choices: add formid to choice list
 * survey: add 3 lines similar to others present
* Convert framework.xlsx and replace its formDef.json file
* Go to the App Designer Preview tab – if the form is not listed there then reload (F5)
