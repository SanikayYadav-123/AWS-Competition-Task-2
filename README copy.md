# AWS-Competition-Task-3



# Architecture 
```text
      VPC
       |
       v
    Subnets 
       |
2 Public Subnets & 2 private Subnets
       |
       v
Internet Gateway & Rote Tables
       |
       v
Rds Creation (Multi AZ)
        |
        |
        v
Checking Instances using ALB DNS
        |
        v
Routing Traffic To Healthy EC2
```
## Step One 
# Created VPC In Ohio Availability Zone 
* CIDR = 10.0.0.0/16
* Created 4 subnets - 2 Public and 2 Private In Two avaliability zones
* public subnet 1 CIDR = 10.0.1.0/24
* public subnet 2 CIDR = 10.0.2.0/24
* private subnet 1 CIDR = 10.0.3.0/24
*  private subnet 2 CIDR = 10.0.4.0/24
#  Created Internet Gateway and Route Table 
  - Added route in route table of internet gateway and also associated the public subntes.

### Screenshot 1 – VPC Architecture


 ![](ss-1.png)

 # Step 2
 ## Deployed two EC2 Instances In two public Subnets Across two availability zones
### EC2 - Instance 1 : Created in Public subnet 1
### EC2 - Instance 2 : Created in Public subnet 2
 ### Screenshot 2 – 2 EC2 Deployment In two public subntes

 ![](ss-2.png)

 # Step 3 
 ## Created  Application Load Balancer in Public subnets
 ### Screenshot 3 – Created ALB

 ![](ss-3.png)

 # Step 4
 ## Created Target group to include that ec2 instances as targets to which ALB distributes the incomming traffic  and configured an HTTP health check using the application health path

## Also Configured the ALB security group to accept HTTP traffic from the internet. Configure the EC2 security group to accept application traffic only from the ALB security group.

 ### Screenshot 4 – ALB Security Group

 ![](ss-4.png)


# Step 5
## Configured Amazon RDS for Multi-AZ deployment and kept it private. Used the appropriate DB subnet group spanning the required Availability Zones.

 ### Screenshot 5 – RDS Fro task 3

 ![](ss-5.png)


# Step 6
## Accessed EC2 instances using ALB DNS 
** ALB DNS: ** http://task-3-alb-688325028.us-east-2.elb.amazonaws.com/

 ### Screenshot 6 – Accessed EC2 instances using ALB DNS

 ![](ss-6.jpeg)


# step 7 
##  Stoped the web service on one EC2 instance  and verified that the ALB stops routing requests
## to the unhealthy target while the healthy target continues serving traffic.

# Task Completed 
