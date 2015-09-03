# Creation

# Controlling user-visibility (who sees what)
User visibility is controlled at several levels:
## Licence
* Salesforce-licence: 
 * can see Dashboards tab
 * can see custom tabs
* Chatter-only (a.k.a. Chatter-plus): 
 * can NOT see Dashboards tab
 * can see custom tabs (Lightning Pages are your best route here)

## User profiles
**NB: Top tip**: You need to **clone** a SalesForce profile type before you can edit all the fields within the profile
* E.g. **Clone** the **Chatter Only User** profile and call it **Chatter Only - Fisher**

## Applications


# Trouble-shooting
If your user can see a tab, but the report does not show then check:
* That the report is in a report folder of which the sharing settings are set to share with this user
* That all objects/custom objects in the report are viewable by that user profile (Setup -> Manage Users -> Users, edit user profile, Custom Object Permissions)

 
