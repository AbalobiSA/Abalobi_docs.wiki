### Community notes/hints for ODK
See [[this Google doc|https://docs.google.com/document/d/1yZK-rth1298T5Xlje5uVNoQOn_QeUXSWEo3lIiOu-9I/edit#]]

It includes:
* Using subforms (under: User_branch for form flow control)
* Troubleshooting/common errors
* Calculate: Use of Javascript library functions
* Using queries (CSV or Ajax)

***
### Using subforms
This is a brief summary of steps, details in the document link above: 
 * Insert a `do section name_of_my_control_sheet` at some point in your **survey sheet**
 * **Create a worksheet** for your **control** subform **&** one sheet **for each subform**
 * Create a **choice_list** in your choices worksheet **for each new sheet** and one **exitpath** (e.g. "Continue" or "Return to previous menu")
 * Add an **entry in your settings sheet** for each new sheet
 * Structure you **branching logic** in the **control** sheet

***
### Repeat groups
* Have a look at the `household` survey example that comes with the Application Designer
* More notes on repeat groups [[here|ODK2-Repeat-Groups]]

***

### Commenting out code (in Survey form)
* If you **put 2 forward dash (“ // “) in the first column** to comment it out, it **won’t be used in the JSON file**
* You can try to spot errors this way while debugging or trying out different version of a prompt
* This doens't work if you make the “comments” column the first column in your sheet

***

### Debugging your survey
* The XLSXConverter should report most problems with your survey. 
* If your survey generates a formDef.json without an error, but the form is not being rendered correctly, first **try stopping the grunt command** (Control-C should prompt to stop), and re-running it. 
* Grunt can sometimes get overwhelmed with changes and stop working. After restarting, test your form.

If there are other problems, the contents of the Javascript Console will be helpful to the ODK core team for debugging. 
* Open the Javascript Console by clicking the icon with the three bars in the top right, select 'More Tools' -> 'Developer Tools' (Ctrl+Shift+I) and then select the Console Tab.
* Right-click and 'Clear Console' to test for errors on a specific action. 
* Click the Filter icon and select Errors to just show errors 
* You can click-and-drag to select all of the debugging output, then copy it, save it to a file, and send the file as an attachment to the opendatakit@ list.

***

###Launch forms from Tables

ODK Tables can present a custom home screen and access, search and/or present all collected data then launch ODK Survey for filling-out surveys or revising information.

From: [https://groups.google.com/d/msg/opendatakit/gBabX2D-ddQ/VLc5ZZnNTn0J]

***

### Customising form layout

[Note: Possibly outdated, from an Oct 2014 post: https://groups.google.com/d/msg/opendatakit/GD0LJWHVmkk/ti-zAqu8xl4J]

Mitch: 
Nearly everything is customizable. See the **grid screen** example.  **[Andrew: This is included in the default install]**

We use handlebars ( http://handlebarsjs.com/ ) to generate the HTML. You can customize these templates by copying and modifying them, and then referring to the copy. If you do customize the templates, you can store your customizations either under the 'assets' directory (e.g., create a directory named 'assets/templates' and place them in there -- for changes that would be shared across forms) or you can store them with your form definition under the tables/tableid/forms/formid/ directory (e.g., in a templates directory under that.

In the ApplicationDesigner, these directories are under the 'app' directory.

The standard templates are in framework/survey/templates

To reference your customized template, create a column in your XLSX survey sheet called 'templatePath'  and then reference the file using a relative path like:

../assets/templates/yourtemplate.handlebars
../tables/tableid/forms/formid/templates/yourtemplate.handlebars

W.r.t. customizations, we would like to move away from JQueryMobile and toward Bootstrap. This would make page transitions ~1.5 seconds faster. This would also enable us to do a more nuanced re-rendering of the screens. No ETA on the change, but it is on our wish list.

***

###How to Define a custom layout using HTML
[ Extracted from grid_screen example and custom_screen.template ]

* The custom screen type enables you to define your own placement and layout of prompts. 
* To use a custom screen, the prompts you want to display on that screen must be bracketed by a begin screen and an end screen row. 
* On the begin screen row, define screen.screen_type to be custom and define screen.templatePath to be the relative path to a Handlebars template used as a basis for the screen contents. 
* The template path is relative to the framework directory (i.e., if the template is in your form's directory, you would specify ../tables/tableid/forms/formid/yourtemplate.template).

* We recommend you start with this template, found in **app/system/survey/templates/custom_screen.template**. 
* Copy and rename this, then delete these descriptions and fill in your own content between the **YOUR CUSTOM CONTENT BEGINS HERE** and the **YOUR CUSTOM CONTENT ENDS HERE** lines (these two lines are Handlebars comment lines and do not appear in the rendered page).

* Within that template (e.g., yourtemplate.template), your prompts are placed using div elements with a field-name attribute equal to your prompt's name. 
 * I.e., to place a prompt named "myPromptName" include this in your template:

`<div field-name="myPromptName">Other (default) content`
`to be displayed if "myPromptName" is not visible<div>`

* The default content is replaced with the prompt if the prompt is visible; otherwise, the default content is displayed.

***
< Add more useful info/links here... >