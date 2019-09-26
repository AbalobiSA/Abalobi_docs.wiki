With the servers and DB being hosted on AWS, security is largely handled in 3 ways:

## SSL certificates
- We use the AWS Certificate Manager which runs in conjunction with the ELB (load balancer) and Route53
- This removes the need for us to manage certs, but provides SSL secured access to our servers by our apps.

## AWS security groups 
- Security groups allow us to set firewall rules limiting who (which computers/servers) can access certain parts of the system (databases, servers)

## AWS Cognito
- We use Cognito to secure access to the servers for our web and mobile apps
- Apps auth to Cognito directly, and then provide the jwt tokens when accessing our servers