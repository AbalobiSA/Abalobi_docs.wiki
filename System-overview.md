# Abalobi

The Abalobi Project is an open-source project built on top of various sytems and platforms.
The following is a list of our projects, the technologies we use, as well as why we use them.

-----

### Overview

This overview is split into the following categories:

- [Mobile Apps](#mobile-apps)
- [Web Apps](#web-apps)
- [Dataserver](#dataserver)
- [Open-source platforms & tools](#open-source-tools)

-----

# Mobile Apps

**Supported devices**:

Android devices running android KitKat 4.4.0 and above.

**Please note**:

iOS is not currently supported for mobile apps as we focus on types of devices most likely to be used by fishers, these devices predominantly being low-cost android smartphones.

-----

### Abalobi Fisher

**Who is it for?**

Fishermen wanting to keep a log of their catch, view stats, and interact with other fishers.

**What can it do?**

Provides a menu to launch various apps providing the following features:

- Fishing catch log & analytics
- Communication between fishers
- Data sharing & export
- Personal accounting
- Viewing latest fishing regulations, notices and management meeting outcome (to be added)
- Configurable language options

**Technical Information**

Tools used:

- Ionic Framework with AngularJS
- Telegram
- ODK Collect (from the OpenDataKit Project)
- Abalobi Fisher Analytics

-----

### Abalobi Register

**Who is it for?**

- Fishermen who want to use the Abalobi Fisher app
- Abalobi Local Fisher Assistants (someone who assists fishers in getting started with Abalobi)
- Fishing co-operatives who want to use the Abalobi Co-op app

**What can it do?**

- Allows fishers to sign up for Abalobi, providing their details.
- Sends fishers a confirmation SMS with their Abalobi username.
The following features are provided:

- User registration (fishers, assistants, co-operatives, data analysts)
- Co-op registration
- Terms & Conditions for data-sharing with DAFF (Department of Agriculture, Forestry and Fisheries)
- Username & Password validation
- Image uploading
- Handling of slow / intermittent mobile connections
- Supports various language configurations



**Technical Information**

Tools used:

- Ionic Framework with AngularJS

-----

### Abalobi Fisher Analytics

**Who is it for?**

Abalobi Fisher Analytics is used by artisanal fishers, as well as Local Fisher Assistants.

**What can it do?**

Provides various charts and analytics to fishers & assistants, which can be used to manage spending, keep track of fishing quotas and provide various other helpful insights.

The following features are provided:

- View income/expenditure per fisher
- View recent trip data
- Secure sign-in supporting multiple users
- View catch volumes over time / per community / species



**Technical Information**

Tools used:

- Ionic Framework with AngularJS
- d3 JavaScript charting library

-----

### Abalobi Monitor Survey

**Who is it for?**

Shoreline monitors employed by the Department of Agriculture, Forestry and Fisheries (DAFF) of South Africa.

**What can it do?**

Allows shoreline monitors to record incoming catches easily and submit to a central database.

The following features are provided:

- Built-in list of species with images, easily searchable
- Record multiple boats simultaneously
- Record weather types, other on-site information
- Save survey data to files for easy recovery



**Technical Information**

Tools used:

- Ionic Framework with AngularJS

-----

### Abalobi Monitor Launcher

**Who is it for?**

Shoreline monitors employed by the Department of Agriculture, Forestry and Fisheries (DAFF) of South Africa.

**What can it do?**

Provides a menu to launch suite of various apps geared towards shoreline monitoring and catch survey.

**Technical Information**

Tools used:

- Ionic Framework with AngularJS



-------

# Web Apps

### Abalobi Hook to Cook

**Who is it for?**

General consumers, wholesale suppliers of fish

**What can it do?**

Fishers are able to tag their catches with scanned QR codes. When a code is scanned by a consumer / supplier, they will be linked to a website providing information about the catch the QR tag is attached to. Consumers and Suppliers are also able to tip / pay for the catch via SnapScan, sending the funds directly to the fisher.

**Information Provided:**

- Fisher name, details
- Approximate Location of catch
- Length of trip
- Boat type used (if available)
- Species information

**Technical Information**

Tools used:

- Angular 2 by Google
- SailsJS API

-----

### Abalobi Monitor Analytics

**Who is it for?**

Data analysts employed by the Department of Agriculture, Forestry and Fisheries of South Africa.

**What can it do?**

Analysts are able to view charted information collected by shoreline & coastal monitors via Abalobi Monitor Survey.

**Information Provided:**

- Catch volume information by Region / Species

**Technical Information**

Tools used:

- Ionic Framework v1
- AngularJS by Google

-----



### Abalobi Administrative Dashboard

**Who is it for?**

Internal analysts & administrators of the Abalobi Project.

**What can it do?**

Administrators are able to:

- View & process pending registrations
- View information belonging to fishers registered on the Abalobi Dataserver
- Overview & various diagnostic charts related to system health
- SMS platform to send messages & alerts to fishers
- View lists of fishers & local assistants per community
- View various other information provided for internal use

**Information Provided:**

- Catch volume information by Region / Species

**Technical Information**

Tools used:

- Angular 2 by Google
- SailsJS API
- MessageG8 SMS API as a service


-----

# Dataserver

Our backend platform consists of a variety of sub-platforms, each with a unique purpose. Together, they collectively form the Abalobi Dataserver.

#### Features

- Continuous data collection
- User profile handling with authentication
- Secure user data ownership ( permission & authentication based )
- Daily validation checks from internal scripts
- Semi-automated signup / registration process
- Configured to be able to easily integrate with multiple platform types

#### Technical Details

- [Salesforce (using free non-profit licences)](SalesForce)
- [Heroku PostgreSQL (database mirror, web-app hosting platform)](Heroku)
- [Skyvia (database mirror)](https://skyvia.com/)
- [Nodejs REST-API & Server - Sails.js](http://sailsjs.com/)
- [MessageG8 SMS API as a service](http://www.messagegate.mobi/)

-----

# Open Source Tools

- [OpenFn](https://www.openfn.org)
- [ODK Collect (Android app)](https://github.com/opendatakit/collect)
- [ODK Aggregate (JSP Server app for handling ODK submissions)](https://opendatakit.org/use/aggregate/)
- Android apps build in Ionic v1 framework with AngularJS


-----

