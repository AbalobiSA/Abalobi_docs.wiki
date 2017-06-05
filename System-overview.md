# Abalobi

The Abalobi Project is an open-source project built on top of various sytems and platforms.
The following is a list of our projects, the technologies we use, as well as why we use them.

-----

### Overview

Our full system spec is split into the following categories:

- [Mobile Apps](#mobile-apps)
- [Web Apps](#web-apps)
- [Dataserver](#dataserver)
- [Open-source platforms & tools](#open-source-tools)

-----

# Mobile Apps

**Supported devices**:

Android devices running android KitKat 4.4.0 and above.

**Please note**:

iOS is not currently supported for mobile apps as we focus on types of devices most likely used by fishers, these devices predominantly being low-cost android smartphones.

-----

### Abalobi Fisher

**Who is it for?**

Abalobi Fisher is our main launcher app, designed to be used by fishers from various backgrounds.

**What can it do?**

Provides a menu to launch suite of various apps providing following features:

- Fishing catch log & analytics
- Communication between fishers
- Data sharing & export
- Personal accounting
- Safety-at-sea system
- Viewing latest fishing regulations, notices and management meeting outcome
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

Abalobi Register is the gateway into the Abalobi system, designed for and used by artisanal fishers.

**What can it do?**

Captures information from fishers, which is then used to register them on the Abalobi Dataserver.
The following features are provided:

- User registration (fishers, managers, data analysts)
- Co-op registration
- Terms & Conditions for datasharing with DAFF (Department of Agriculture, Forestry and Fisheries)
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

Abalobi Fisher Analytics is used by artisanal fishers, as well as managers in fishing communities.

**What can it do?**

Provides various charts and analytics to fishers & managers, which can be used to manage spending, keep track of fishing quotas and provide various other helpful insights.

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
- View lists of fishers & managers per community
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

