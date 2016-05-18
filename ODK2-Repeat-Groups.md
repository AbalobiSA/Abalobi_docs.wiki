* Also have a look at the `household` survey example that comes with the Application Designer

***
From the [ODK page](https://opendatakit.org/use/2_0_tools/):

**Improved treatment of repeat-groups**

* In the 2.0 tools, we have eliminated the concept of a repeat-group. 
* In its place, we provide prompts that enable you to open and edit other surveys with links back to the originating survey (if desired). 
* These prompts can describe a sub-form (nested) relationship among the surveys (e.g., household and household-member) or they can represent arbitrary relational linkages across your data (e.g., tea-houses and tea-types).


***
A bit more info [here](https://opendatakit.org/use/2_0_tools/active-distribution/odk-application-designer-2-0-rev200/odk-xlsxconverter-2-0-rev200/#usingQueries)

Scroll down to the paragraph beginning with "linked_table is the other use for the queries worksheet"

And [here](https://opendatakit.org/use/2_0_tools/active-distribution/odk-application-designer-2-0-rev200/odk-xlsxconverter-2-0-rev200/#otherFeatures)

***

### Basics

Repeat groups (ODK1.x) are now effected by creating a second form and linking to that from the main form.

***
### Skipping "Add instance" page

* Add an `initial` sheet to your xlsx
* Add this code:

    `clause`

    `do section survey`

    `goto _finalize`

This skips the `finalize` screen where the user chooses to `ave as incomplete or finalized and instead saves as finalized.

***
### Accessing loop variables
* E.g. You have a multiple select with a number of fish species selected. 
* You would like to iterate over the species and ask for the weight/number of each species caught