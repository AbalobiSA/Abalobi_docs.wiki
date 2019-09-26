## Approach
* ABALOBI has chosen to separate analytics and detailed reporting from the core platform code as far as possible
* This allows for data specialists to create reports/dashboards
* This means that creation of new views does not bottleneck with the system developers
* We chose Microsoft PowerBI. This was largerly due to the fact that our data was initially housed in SalesForce and it had the best SalesForce support of the platforms considered (allowed for Master-Detail linked tables)

## Technical details
* A data-warehouse set up on and EC2 with MSSQL Server
* Daily scheduled activation of the instance to pull, clean and format latest data from live databases
* Daily scheduled pull of latest data-warehouse data to PowerBI reports/dashboards

## Fisher Analytics
* We do provide an embedded PowerBI view of data to fishers in the Fisher App
* This is however rather data intensive and thus slow to load in poor connectivity areas. It also does not allow caching for offline viewing.
* In the Fisher app we have implemented basic analytics that is low on data usage and caches for offline viewing. 
* Views provided are:
  * List of trip logs
  * Expenses total and breakdown
  * Income total and breakdown
  * Species totals
* Data in these views is always up-to-date, as long as the fisher has an internet connection
