# Three-Tier Architecture on AWS:
This project implements a scalable and secure three-tier web application architecture on Amazon Web Services (AWS), consisting of web, application, and database tiers.

## Step 1: Plan Your Architecture:

- Web Tier: Handles user requests (EC2 + Load Balancer).

- Application Tier: Processes business logic (EC2 or ECS).

- Database Tier: Stores persistent data (RDS or DynamoDB).

- Decide on VPC, subnets, and security groups for network isolation.

## Step 2: Set Up VPC & Subnets:

- Create a VPC.

- Create Public Subnet(s) for Web Tier (accessible from Internet).

- Create Private Subnet(s) for App & Database Tiers (no direct Internet access).

- Set up an Internet Gateway for public subnets.

- Configure Route Tables for proper routing.

![](./img/Screenshot%202025-09-28%20135632.png)

![](./img/Screenshot%202025-09-28%20135750.png)

![](./img/Screenshot%202025-09-28%20135850.png)

![](./img/Screenshot%202025-09-28%20135940.png)

![](./img/Screenshot%202025-09-28%20140022.png)

## Step 3: Web Tier Setup:

- Create a Launch Template / Custom AMI for your EC2 web servers.

- Set up an Auto Scaling Group in public subnets.

- Deploy an Internet-Facing Application Load Balancer to distribute traffic.

- Attach Security Groups allowing HTTP/HTTPS traffic from the Internet.

![](./img/Screenshot%202025-09-28%20140122.png)

![](./img/Screenshot%202025-09-28%20140305.png)

![](./img/Screenshot%202025-09-28%20182532.png)

![](./img/Screenshot%202025-09-28%20182606.png)

## Step 4: Application Tier Setup:

- Launch EC2 instances or ECS/EKS for your application servers in private subnets.

- Connect app servers to Web Tier Load Balancer or internal load balancer if needed.

- Set security groups to allow traffic only from Web Tier.

![](./img/Screenshot%202025-09-28%20182638.png)

![](./img/Screenshot%202025-09-28%20182711.png)

## Step 5: Database Tier Setup:

- Launch RDS (MySQL/PostgreSQL/etc.) or DynamoDB in private subnets.

- Configure DB Security Groups to allow access only from Application Tier.

- Enable multi-AZ deployment for high availability (optional).

![](./img/Screenshot%202025-09-28%20182741.png)

## Content Distribution & Storage Services:

- Amazon S3 (Storage): Securely stores static files like images, videos, and documents.

- Amazon CloudFront (Content Delivery): Delivers content globally with low latency using edge locations.

- Versioning & Lifecycle Management: Maintains file versions and automates storage optimization.

![](./img/Screenshot%202025-09-28%20182814.png)

![](./img/Screenshot%202025-09-11%20011442%20copy.png)

![](./img/Screenshot%202025-09-28%20140340.png)

![](./img/Screenshot%202025-09-28%20140412.png)

## Three-Tier Web Application (Summary):
A scalable and secure web application built on AWS using a three-tier architecture with Web, Application, and Database tiers. It uses Auto Scaling EC2, Load Balancer, Amazon RDS, S3 + CloudFront, and VPC security for isolation and protection.