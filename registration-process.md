1 - Create SF users  
==================

1. [Open Ablb_Registrations page](https://eu5.salesforce.com/a0l/o)
2. Click on the new Registration entry you want to action
3. Click on the button "Create New User". Ensure that the output shows successful user creation. Note any errors (e.g. boat or pwd problems)

Repeat for all users before going on to next step

2.1 - Use Node Server for new members
================================

Run `node index` in the registration directory, which will generate the required `newusers.csv`


2.2 - Manually Export list of registrations 
==================================
Use [SF Workbench](https://workbench.developerforce.com/query.php) or DataLoader to export the new registrations:    
(set the date as needed)
```
SELECT AA_assigned_username__c, AA_assigned_abalobi_id__c, password__c,home_community__c FROM Ablb_Registration__c WHERE CreatedDate > 2017-01-17T00:01:01+02:00
```

Modify column headers to: 
```
Username
FullName
Password
Community
```

Delete any rows that don't need to be processed (duplicates or already processed)

Save as newusers.csv



3 - Update ODK form with new users: 
==================================
- Run "Download Fisher Forms" from the [Abalobi Dashboard](http://abalobi-dashboard-ng2.herokuapp.com/)	
- Extract the zip file - should have a form xml and a zip.  Check that List_Fishers.csv has some new fishers added. (Managers/Assistants won't show here)
  
Log in to: 
https://abalobi-fisher.appspot.com/Aggregate.html#management/forms///

> (Avoid going directly to the Submissions tab (https://abalobi-fisher.appspot.com/Aggregate.html) as it chows our free quota <datastore-read operations>)
  
```  
Click "Add New Form"
Upload the xml Form Definition
Upload the zip media files   **(NB!! Ensure the media file zip always has the same name as before, otherwise multiple zip files are downloaded with the form to fishers' phones)**
Click Upload Form. This may take a while.
```
Once done, go back to the Forms List, click on the Title of the form and search for the second "version" string - check that it is as expected (starts with today's date)
  
4 - Add new users to ODK Aggregate  
==================================
(if not already logged in) Log in to: 
[Abalobi ODK Permissions](https://abalobi-fisher.appspot.com/Aggregate.html#admin/permission///)
 
 Click "DOWNLOAD current UsersAndCapabilities.csv". Save file locally.
 Make a copy of the file new_UsersAndCapabilities.csv
 
 Copy newusers.csv into the bottom of new_UsersAndCapabilities.csv  (leave out the Community column)
  Copy "ODK" into all new users 
 Copy "X" into all new users   (NB - not the Anonymous user)
 
 NB: DON'T REMOVE any users from the list - this will delete them.
 
 Save
   
 On Aggregate, Click "UPLOAD UsersAndCapabilities.csv" and supply newusers.csv 

 
 
5 - Set ODK passwords
==================================
	MANUALLY:
	---------
	Click on Change Password on correct username (be careful of multiple users with similar names)
	Scroll upwards to find the pop-up, and copy and paste the correct password from newusers.csv
	Repeat for each registration
	
	WITH SCRIPT:
	------------
	LOG OUT OF SF before using scripts
	Use https://github.com/jovaee/ODK-Bot/  :
        Set credentials in secrets.py
		Rename newusers.csv to test.csv
		
  
6 - Set SF passwords
==================================
	MANUALLY:
	---------
	Open login.salesforce.com (can do this in private/incognito browser if you're currently logged in)
	Login using new username and pwd:000000
	Set new password as per  newusers.csv
	Set answer to secret question (town of birth) from Community column of newusers.csv
	Logout
	
	Login again using new username and new pwd
	Select "I don't want to register my mobile phone"
		
	WITH SCRIPT:
	------------
	LOG OUT OF SF before using scripts
	Use https://github.com/AbalobiSA/Salesforce-Bot :
        Set credentials in secrets.py
		Rename newusers.csv to test.csv
	

7 - SMS users that registration is complete:
==================================
	Open Ablb_Registrations page
	Click on the new Registration entry you want to action
	Click on the button "Send Username via SMS".  Note any errors on popup/

	Repeat for all users