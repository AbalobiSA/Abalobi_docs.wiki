Since Jan 2019 ABALOBI has migrated it's systems to AWS. 

We currently make use of the following AWS services:
- EC2 - run most of our servers and one site (HookToCook)
- Cognito - User management is provided by Cognito. It handles the management
part as well as providing services for authentication of users. Users can
login using the system and are then provided a token that can be used to access
secured resources.
- Website hosting - This is currently achieved with S3 bucket hosting. S3 allows
for Angular apps to be deployed.
- Route 53 - To handle ABALOBI domain registration and routing
- Elastic Load Balancing - To balance the traffic loads between servers
- RDS: Aurora - A MySQL instance is set up to handle ABALOBI's non-marketplace
data (i.e. fisher and monitor data)
- Lambda - Used to run cron jobs
- SES - Used for sending all ABALOBI-related e-mails