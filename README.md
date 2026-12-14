# VProfile Multi-Tier Deployment on AWS

I deployed VProfile, a sample Java web application from HKH Infotech, on AWS. I did not write the application. My work was the AWS setup and deployment.

## Architecture

```mermaid
flowchart LR
    U[User] --> A[Application Load Balancer]
    A --> T[Tomcat on EC2<br/>Auto Scaling group 1-4]
    S[(S3: WAR file)] --> T
    T --> D[(Database<br/>vprofile-db01)]
    T --> M[Memcached<br/>vprofile-mc01]
    T --> R[RabbitMQ<br/>vprofile-rm01]
```

## Components

| Component | Purpose |
|---|---|
| Application EC2 (Ubuntu, Tomcat 10) | Runs the VProfile WAR |
| Database EC2 | Stores application data |
| Memcached EC2 | Caching |
| RabbitMQ EC2 | Message broker |
| Application Load Balancer | Entry point for user traffic |
| Auto Scaling group and Launch Template | Manage the application servers (minimum 1, desired 1, maximum 4) |
| S3 | Stores the built WAR file |
| IAM role | Lets EC2 access S3 without stored access keys |
| Security Groups | Separate groups for the load balancer, application and backend |

## Deployment

1. Build the WAR file with Maven from the application source:

   ```bash
   mvn install
   ```

2. Upload it to S3:

   ```bash
   aws s3 cp target/vprofile-v2.war s3://<your-bucket>/
   ```

3. On the application server, download it and deploy it to Tomcat:

   ```bash
   sudo aws s3 cp s3://<your-bucket>/vprofile-v2.war /tmp/
   sudo systemctl stop tomcat10
   sudo rm -rf /var/lib/tomcat10/webapps/ROOT /var/lib/tomcat10/webapps/ROOT.war
   sudo cp /tmp/vprofile-v2.war /var/lib/tomcat10/webapps/ROOT.war
   sudo systemctl start tomcat10
   ```

4. Open the load balancer DNS name in a browser and log in.

## Screenshots

### Application
![Login page](screenshots/01-application-login-page.png)
![Application running](screenshots/02-application-running.png)

### Load balancer and target group
![Load balancer](screenshots/03-load-balancer.png)
![Healthy target](screenshots/04-target-group-healthy.png)

### Auto Scaling and EC2
![Auto Scaling group](screenshots/05-auto-scaling-group.png)
![EC2 instances](screenshots/06-ec2-dashboard.png)

### S3 and deployment
![S3 bucket](screenshots/07-s3-bucket.png)
![Deployment over SSH](screenshots/08-ssh-deployment.png)

### Security group
![Application security group](screenshots/09-security-group.png)

## Limitations and next steps

- The AWS resources and deployment steps were done manually. Automate them with Terraform and a CI/CD pipeline.
- Only the application tier is in an Auto Scaling group. The database, Memcached and RabbitMQ each run on one instance.
- Limit the EC2 IAM role to read-only access on the artifact bucket.
- Add HTTPS on the load balancer.

## Author

Kush Arora ([@kush1306](https://github.com/kush1306))

## What I Learned

This project gave me a much clearer picture of how production-style deployments work on AWS — not just spinning up servers, but thinking about scalability, availability, and how services like EC2, S3, ALB, and Auto Scaling all work together. It also helped me get more comfortable working on Linux servers from the command line and managing a deployment end-to-end, from build to live application.
