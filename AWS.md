In January 2019 ABALOBI migrated it's systems to AWS.

We currently make use of the following AWS services:
- **EC2**
   - run most of our servers and one site (HookToCook)
- **Cognito**
  - User management is provided by Cognito.
  - It handles the management part as well as providing services for authentication of users.
  - Users can login using the system and are then provided a token that can be used to access
secured resources.
- **Website hosting**
  - This is currently achieved with S3 bucket hosting.
  - S3 allows for Angular apps to be deployed.
- **Route 53**
  - To handle ABALOBI domain registration and routing
- **ELB** = Elastic Load Balancing
  - To balance the traffic loads between servers.
  - This was also required to allow for SSL via AWSs SSL services
- **RDS**:
  - Aurora - A MySQL instance for ABALOBI's fisher and monitor data (i.e. non-marketplace
data)
- **Lambda** (serverless code/API)
  - Used for cron-type jobs, e.g. validation scripts
- **Cloudwatch**
  - Schedule regular events (see Lambda above)
  - Monitor server status
- **SES**
  - Used for sending all ABALOBI-related e-mails
