# Creation
...  To be completed ...

# Controlling user-visibility (who sees what)
User visibility is controlled at several levels:
* Licence
* User profiles
* Permission sets

## Licence
* Salesforce-licence: 
 * can see Dashboards tab
 * can see custom tabs
* Chatter-only (a.k.a. Chatter-plus): 
 * can NOT see Dashboards tab
 * can see custom tabs (Lightning Pages are your best route here)

## User profiles
* Setup -> Manage Users -> Profiles

**NB: Top tip**: You need to **clone** a SalesForce profile type before you can edit all the fields within the profile
  E.g. **Clone** the **Chatter Only User** profile and call it **Chatter Only - Fisher**

* You can set which custom tabs each user Profile may see
 * Note that under Custom Tab Settings both custom tabs for Salesforce browser **and** custom tabs for SF1 (Lightning Pages) are listed - don't get confused!
 * Set to "Hidden" if that user profile may not see the tab in SF1
 * Set to "Default On" if that user profile must see the tab in SF1
 * Also set to "Hidden" if only some specific users with that profile may see the tab
  * e.g. Only Struisbaai manager may see the STB-Mgr tab, and only Lambertsbaai manager may see the LMB-Mgr tab, although both have the Chatter-Only-Mgr user profile
  * These tabs will then be individually allocated with Permission sets
  
 
## Permission sets
* Setup -> Manage Users -> Profiles
* These are used for assigning viewing rights to a specific user or list of users
* These override settings allocated within User Profiles

### Create a Permission set
* When prompted for a User Licence, note that:
 * Setting a specific User Licence type (e.g. Chatter-Only) will only allow allocation of this permission set to users of that type
 * Leaving it as **--None--** will allow allocation of this set to all user types, **BUT**:
  * If you assign a permission set with no associated user license, all of its enabled settings and permissions must be allowed by the user’s license, or the assignment will fail. [More info here.](https://help.salesforce.com/HTViewHelpDoc?id=perm_sets_assigning.htm&language=en_US)

### Showing specific custom tabs (Lightning Pages) with a permission set
* Open an existing permission set (or create a new one)
* Go to **Object Settings**
* Click on the custom tab you want to display for these users
* Click **Edit**
* Tick the **Visible** box and then **Save**


### Assign a permission set to a user
* Open an existing permission set
* Select **Manage Assignments** button at the top
* Select and assign users


# Trouble-shooting
## If your user can see a tab, but the report does not show
Check that:
* That the report is in a report folder of which the sharing settings are set to share with this user
* That all objects/custom objects in the report are viewable by that user profile (Setup -> Manage Users -> Users, edit user profile, Custom Object Permissions)

## If your user can't see a tab
Check that:
* The user has the correct Profile assigned to him/her (Setup -> Manage Users -> Users -> Edit user)
* Either:
  * (a) The user Profile has the Custom Tab visibility set to **Default On** (Manage Users -> Profiles -> Edit profile -> Custom Tab Settings)

  OR

  * (b) There is a Permission set (Setup -> Permission Sets) which has: 
    * (i)  The custom tab marked as visible (Permission Sets -> click on permission set -> Object Settings -> click on desired tab -> Edit -> tick Visible)
    * (ii) The user assigned to the Permission Set   (Permission Sets -> click on permission set -> Manage Assignments)
 
