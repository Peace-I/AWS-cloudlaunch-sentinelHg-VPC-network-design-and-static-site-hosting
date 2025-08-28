# AWS CloudLaunch Project

## Overview
This project details how to host a static site securely on S3 and CloudFront, and designing a VPC network layout for CloudLaunch for its SentinelHg (A healthtech security application) project, while also ensuring cost-effectiveness.
The goal of this project was to:
- Deploy a static webpage with Amazon S3.
- Create an IAM user and configure IAM policies to enforce secure user access.
- Design a VPC network layout and implement VPC policies for controlled network communication.
- Integrate AWS security tool (CloudFront) for latency and web traffic security.

# TASK 1: S3 Buckets Provisioning and Configuration, Static Site Hosting, and Creation Of IAM User and Custom Policy

## S3 Buckets Provisioning and Configuration and Static Site Hosting
### S3 Bucket 1: cloudlaunch-site-bucket-sentinelhg
Created an s3 bucket and named it “cloudlaunch-site-bucket-sentinelhg”, then made the bucket a public static website (with read-only permission)

### Steps:
#### A. Uploading files to S3 bucket
i. Created an S3 bucket named “cloudlaunch-site-bucket-sentinelhg” (note: sentinelhg was added due to bucket name ownership rule on AWS).

ii. Within the cloudlaunch-site-bucket-sentinelhg, I clicked on “Upload”, then “Add file”.

iii. Selected the index.html file and other relevant folders of the application.
Clicked Upload.

This step successfully created and uploaded files.

#### B. Configuring static website hosting for “cloudlaunch-site-bucket-sentinelhg” bucket
i. Opened the bucket: cloudlaunch-site-bucket-sentinelhg.

ii. Went to “Properties”, then “Static website hosting”, then “Edit”, then “Enable”.

iii. Set: Index document = index.html

iv. Clicked on “Save”.

#### C. Making bucket objects publicly readable
i. Clicked on “Permissions” tab, and under “Block public access”, turned off “Block all public access” and saved.

ii. Clicked on “Permissions” tab, then “Bucket policy”, then “Edit”, wrote the policy below and saved.

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadObjectsForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cloudlaunch-site-bucket/*"
    }
  ]
}

#### D. Testing the static site
i. Still on the same bucket, went to the “Properties” tab, then copied the wesite endpoint URL under “Static website hosting” and confirmed it’s accessible on the browser.

S3 Static Site URL: http://cloudlaunch-site-bucket-sentinelhg.s3-website.eu-north-1.amazonaws.com/

#### E. Adding CloudFront for HTTPS + caching
i. From the AWS console, went to CloudFront”, then “Create Distribution”.

ii. Set Origin domain to http://cloudlaunch-site-bucket-sentinelhg.s3-website.eu-north-1.amazonaws.com/

iii. Enabled WAF security (For Security against common security threats).

iv. Completed other configurations.

v. Clicked on “Create distribution”.

vi. After cloudfront distribution is deployed, I copied the CloudFront domain name: https://dgj6n9jvmsvsf.cloudfront.net/, and tested it’s working.


### S3 Bucket 2: cloudlaunch-private-bucket-sentinelhg
Created bucket 2 and did nothing to make it public, i.e. I left public access blocked and included no bucket policy.


### S3 Bucket 3: cloudlaunch-visible-only-bucket-sentinelhg
Created bucket 3 and did nothing to make it public, i.e. I left public access blocked and included no bucket policy.


## Creation Of IAM User and Custom Policy For Accessing S3 Resources
The objective of this phase is to create a user named cloudlaunch-user with the following permissions:
- Access limited to only the above three buckets.
- ListBucket on all three.
- GetObject/PutObject on cloudlaunch-private-bucket only.
- GetObject on cloudlaunch-site-bucket only.
- No DeleteObject permissions anywhere.
- No access to cloudlaunch-visible-only-bucket content.

### Here are the steps I followed:

#### A. Creation Of Custom Policy
From the AWS Management Console, opened IAM, then “Policies”, clciked on “Create policy”.
Selected the JSON tab and wrote the policy attached to this repository in “iam-user-policy.json” file, and saved.

#### B. Creation Of IAM User
i. Still under IAM, clicked on “Users”, then “Add users”, and filled the following:
 
  - User name: cloudlaunch-user
  
  - Access type: Console

ii. Clicked Next, and under “Permissions”, I selected “Attach existing policies directly”, searched and selected the IAM user policy I created earlier.

iii. Enabled “Change password on next login” for the IAM user.
iv. Clicked on “Create user”.

*Result: This step created an IAM user called "cloudlaunch-user", with a policy attached to them, that gives them access to the resources they need to have access to.*


# TASK 2: VPC Network Layout Design
Objective: To design a VPC layout for cloudlaunch project, since they have public and private infrastructures, including a database. This aims to establish a secure, isolated, and private network environment within the cloud, to gain control over the cloud infrastructures, enhance security, improve performance, and maintain flexibility.

## Steps

### A. Created the VPC
i. On the AWS Console, opened VPC, clicked on “Create VPC”, and filled the following details:
  - Resources to create: VPC only
 
  - Name: cloudlaunch-vpc
 
  - IPv4 CIDR: 10.0.0.0/16

ii. Clicked on “Create VPC”.

### B. Created the subnets
i. Selected “Subnets” under VPC, and created 3 subnets in different AZ with the following details:
  - VPC: cloudlaunch-vpc
 
  - Subnet 1: cloudlaunch-public-subnet with CIDR as: 10.0.1.0/24
  
  - Subnet 2: cloudlaunch-application-subnet with CIDR as: 10.0.2.0/24
 
  - Subnet 3: cloudlaunch-database-subnet with CIDR as: 10.0.3.0/28

### C. Created the Internet Gateway (IGW)
i. Selected “Internet gateways” under VPC, and created an intenet gateway named cloudlaunch-igw

ii. Attached the internet gateway to the cloudlaunch VPC by selecting cloudlaunch-igw that I just created, then “Actions”, then “Attach to VPC”, and chose "cloudlaunch-vpc". Clicked on “Attach internet gateway”.

### D. Created the Route tables
Selected “Route tables” under VPC, and created 3 route tables.

#### Route table 1: Public Site
i. Created a route table named: cloudlaunch-public-rt , with VPC as: cloudlaunch-vpc

ii. Edited route table 1 (cloudlaunch-public-rt) to include the following: Destination: 0.0.0.0/0 , Target: Internet Gateway: cloudlaunch-igw

iii. Still on cloudlaunch-public-rt , edited the subnet association to include the cloudlaunch-public-subnet I created earlier.

#### Route table 2: Application
i. Created a route table named: cloudlaunch-app-rt , with VPC as: cloudlaunch-vpc

Did not add any route. Left only the local route.

ii. Still on cloudlaunch-app-rt , edited the subnet association to include the cloudlaunch-application-subnet I created earlier.

#### Route table 3: Database
i. Created a route table named: cloudlaunch-db-rt , with VPC as: cloudlaunch-vpc
Did not add any route. Left only the local route.

ii. Still on cloudlaunch-db-rt , edited the subnet association to include the cloudlaunch-database-subnet I created earlier.

*Result of what has been done so far under task 2 (VPC):*
*The public subnet (cloudlaunch-public-subnet) has an internet route via the internet gateway, while the application (cloudlaunch-application-subnet) and database (cloudlaunch-database-subnet) subnets are fully private.*

### E. Security groups
Created two security groups: One that allows HTTP within the VPC only and another for app subnet only.

#### Security group 1: Application
i. Under VPC, clicked on “Security groups” and created a security group with name as: cloudlaunch-app-sgand selected VPC as: cloudlaunch-vpc

ii. Added Inbound rules with the details:
  - Type: HTTP (TCP 80)
  - Source: Custom (10.0.0.0/16 ): allows HTTP within the VPC only

#### Security group 2: Database
i. Under VPC, clicked on “Security groups” and created another security group with name as: cloudlaunch-db-sgand selected VPC as: cloudlaunch-vpc

ii. Added Inbound rules with the details
  - Type: MySQL/Aurora (TCP 3306)
  - Source: Custom (10.0.2.0/24): app subnet only

### F. IAM permissions for read-only VPC visibility (for cloudlaunch-user)
#### Goal: IAM user (cloudlaunch-user) should have read-only (list/view) access to the VPC alone and its components (subnets, route table, security groups).

#### Implementation:
i. Went back to IAM, clicked on "Policies"

ii. Clicked to open the previously created “cloudlaunch-user-s3-policy”, clicked on “edit”, selected JSON, and included the permission below to the existing one:

{
			"Sid": "AllowReadOnlyOnVPCAndComponents",
			"Effect": "Allow",
			"Action": [
				"ec2:DescribeVpcs",
				"ec2:DescribeSubnets",
				"ec2:DescribeInternetGateways",
				"ec2:DescribeRouteTables",
				"ec2:DescribeSecurityGroups"
			],
			"Resource": "*"
}

## Project Links
S3 static site link: http://cloudlaunch-site-bucket-sentinelhg.s3-website.eu-north-1.amazonaws.com/

CloudFront URL: https://dgj6n9jvmsvsf.cloudfront.net/

