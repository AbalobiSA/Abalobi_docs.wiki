# Web Apps

-----

# Apps:
- [ABALOBI Hook to Cook](#abalobi-hook-to-cook)
- [ABALOBI Admin Panel](#abalobi-admin-panel)
- [ABALOBI Register](#abalobi-register)

-----
### ABALOBI Hook to Cook

**Who is it for?**

Patrons in restaurants

**What can it do?**

Patrons can view the story behind their seafood:

- Fishers tag their catches with QR codes
- Restaurants and chefs receive a batch QR code with each order, linked to the QR codes of the fishers who supplied their seafood
- The batch QRs are made available to patrons eating the seafood
- When a QR code is scanned by a patron (or chef), they can view information on who/where/how their seafood was sourced.

**Information Provided:**

- Fisher name, bio, quotes
- Community where catch was landed
- Species information
- Length of trip
- Boat type used (if available)

**Technical Information**

Tools used:

- Angular 2
- SailsJS API

-----



### ABALOBI Admin Panel

**Who is it for?**

- ABALOBI Staff
- Organisations running projects using the ABALOBI platform
- System Administrators

**What can it do?**

- Manage Fisher data
  - View & process pending registrations
  - View and edit profile info
  - View trip log data
  - Bulk-SMS platform to send messages & alerts to fishers    


- Manage Marketplace data
 - View & process pending registrations
 - View and edit user profiles, including Hook To Cook bio and images
 - View user order history
 - View listings
 - Merge listings
 - Process orders
 - Process payments to fishers


- Manage lists
  - Communities
  - Species / Products

  - Analytics - access in-depth BI views and stats
- Submit support tickets
- Overview & various diagnostic charts related to system health
- View various other information provided for internal use
- Role-based access for security

**Technical Information**

Tools used:

- Angular 2
- SailsJS API
- Clickatell SMS API
- AWS Cognito for securing logins

---

### ABALOBI Register

**Who is it for?**

- Fishers who want to use the ABALOBI Fisher app
- ABALOBI Local Fisher Assistants (someone who assists fishers in getting started with ABALOBI)
- Restaurants or chefs who want to buy fish through the ABALOBI Marketplace

**What can it do?**

Fishers:
- Allows fishers to sign up to use the ABALOBI Fisher app.
- Sends fishers a confirmation SMS with their ABALOBI username.

Restaurants and chefs:
- Allows registration for buying seafood via the ABALOBI Marketplace app
- Capturing of company info, notification e-mails

**Technical Information**

Tools used:
- Ionic Framework with Angular2 
