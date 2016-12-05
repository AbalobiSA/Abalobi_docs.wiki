Under Setup:
**Create -> Objects**
Click on the custom object (e.g. Ablb_Registrations)   (not Edit/Del)
Scroll down to **Buttons, Links, and Actions**
Click **New Button or Link**

Supply Label/Name/Description

Set the following:
*Display Type: Detail Page Button
*Behaviour: Execute JavaScript

Into the space for code paste the following:
```
{!REQUIRESCRIPT("/soap/ajax/29.0/connection.js")}
{!REQUIRESCRIPT("/soap/ajax/29.0/apex.js")}
var result = sforce.apex.execute("Ablb_NewUserFromRegistrationInfo","generateNewUser",{registrationId:"{!
Ablb_Registration__c.Id}"});
alert(result);
window.location.reload();
```

Replace Ablb_Registration__c with your object name
Replace Ablb_NewUserFromRegistrationInfo with your class name
Replace generateNewUser with your method/function name
Replace registrationId with your method/function parameter name

Save.

Add button to the object layout.

If your class sends information to an external URL (e.g. OpenFn), Add the URL to:
Setup -> Security Controls -> Remote Site Settings
