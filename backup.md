The Abalobi data capturing and display is supported by several elements:

# OpenDataKit
[opendatakit.org](opendatakit.org)

To quote their site: Open Data Kit (ODK) is a free and open-source set of tools which help organizations author, field, and manage mobile data collection solutions.

We use ODK to:
* Create forms for inputting survey data on mobile phones (via the ODK Collect app)
* Store the data captured on a central server (ODK Aggregate, typically running on a free Google AppEngine)

# Open[Fn]
[www.openfn.org](www.openfn.org)

Open[Fn] allows automatic transfer of data between different systems.
We use Open[Fn] to map all our survey data into Salesforce.

# SalesForce
[www.salesforce.com](www.salesforce.com)

SalesForce is actually built as for CRM (Customer Resource Management) - for sales teams needing to keep track of all their sales-leads and to track performance.

The reason why we are using it is:
* It is a highly customisable database. Even though it was designed for CRM, it can be used for something completely different, like storing a database of fisher catch data.
* It provides a **free enterprise licence for non-profits**, providing 10 full SalesForce licences, and discounted further licences.
* It provides built-in reporting and dashboard features for visualising data

# SalesForce1
This is a free mobile app for SalesForce.
It gives users access to report charts and data. We use it to feed reports from the fisher catch data right back to the fisher who is logging the data.

# Abalobi Register
This is an open-source mobile app, hosted on the play store. We use
this to sign-up new fishers on the Abalobi system. Information from this
app gets sent through to OpenFn, and mapped across to SalesForce.

# Abalobi Fisher Analytics
An open-source mobile app, hosted on the play store. Fishers use this
app to view their catch / expenses data.

# Abalobi Fisher
An open-source mobile app, this is the main launcher app that is used
as a gateway to all the other apps in the abalobi app suite.