# Abalobi

The Abalobi Project is an open-source project built on top of various sytems and platforms.
The following is a list of our projects, the technologies we use, as well as why we use them.

-----

### Overview

Our full system spec is split into the following categories:

- Mobile Apps
- Web Apps
- Dataserver
- Open-source platforms & tools

-----

# Mobile Apps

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



-------

### Dataserver

#### Features

- Continuous data collection
- User profile handling with authentication
- Secure user data ownership ( permission & authentication based )
- Daily validation checks from internal scripts
- Semi-automated signup / registration process
- Configured to be able to easily integrate with multiple platform types

#### Technical Details

- Salesforce (using free non-profit licences)
- Heroku PostgreSQL (database mirror, web-app hosting platform)
- Skyvia (database mirror)
- Nodejs REST-API & Server - Sails.js

-----

### Open Source Tools

- OpenFn
- ODK Collect (Android app)
- ODK Aggregate (JSP Server app for handling ODK submissions)
- Android apps build in Ionic v1 framework with AngularJS




Daily validation check
List of apps
Short list for each one ( bluuet points ) of features & what they allow a user to do

for each app / system part

- Who is it for?
- What can it do

Web apps:
- Abalobi Hook2Cook
- Monitor Analytics
- Internal Dashboard

Scripts:
- Abalobi Validation Scripts

Android versions supported:
(Footer of app section)

iOS not currently supported for mobile apps
as we focus on types of devices most likely used by fishers