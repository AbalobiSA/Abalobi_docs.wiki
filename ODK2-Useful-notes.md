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
< Add more useful info/links here... >