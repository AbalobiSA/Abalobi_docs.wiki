From [[rev200 documentation|https://opendatakit.org/use/2_0_tools/active-distribution/odk-application-designer-2-0-rev200/#ODK_Tables_Designing_a_Custom_View]] - may change with time:

***

One of the most powerful aspects of ODK Tables is its ability to run HTML and
JavaScript pages as the skin of the app. 

Through a Javascript API presented to these files, you can query the database and control the app.

###Writing Your Own Web Files

To write your own file, first decide on the tableid for your table and instantiate a directory using the grunt command (If you have not already created it when creating a form):

`grunt addtable:tableid`

* This grunt task creates the needed directory structures and also constructs the html and javascript files with the necessary features for working within the Chrome development environment.
* These files need content from your data-table in order enable you to begin creating your custom screens. The steps to accomplish that are outlined in the next section.

* Once the content is available on your computer, you should be able to **use the File Browser within the ODK ApplicationDesigner to open the custom views** created via the `grunt addtable:tableid` command, earlier, and begin accessing the [['odkData', 'odkTables', and 'odkCommon' objects|https://opendatakit.org/use/2_0_tools/active-distribution/odk-application-designer-2-0-rev200/#Understanding_the_Web_File]] with the JavaScript API to access columns and row values within the data.

* Each time you **save your changes** to the HTML or Javascript files, the ODK ApplicationDesigner environment **will reload the page**, enabling you to immediately see the effects of your changes. 
*If this does not seem to be happening, terminate the grunt command, close your Chrome browser and re-run grunt (Grunt sometimes gets confused and this will reset it).

* As with ODK Survey, you can use the Javascript Console to look for and fix errors in your HTML/Javascript.