# TASK 2: Secure Three-Tier AWS Architecture

## 1. Project Overview

This project demonstrates the implementation of a secure three-tier architecture on AWS using Amazon VPC, Amazon EC2 and Amazon RDS.

The architecture separates the infrastructure into three logical tiers: Web, Application and Database. Each tier has its own security group, ensuring that communication is permitted only between authorized layers.

The web tier is publicly accessible, while the application and database tiers remain private.

## 2. Business Scenario

An e-commerce company wants to improve the security of its infrastructure by separating its web application into three layers.

Public users should access only the web tier. The application tier must accept requests only from the web tier, and the database tier must accept connections only from the application tier.


## 3. Architecture

- **Web Tier:** Public subnet hosting the web EC2 instance.
- **Application Tier:** Private subnet hosting the application EC2 instance.
- **Database Tier:** Private subnets hosting Amazon RDS MySQL.
- **Internet Gateway:** Provides internet connectivity to the public tier.
- **Security Groups:** Control traffic between the three tiers.

## Diagram 
![](diag.png)

### Screenshot 1 :VPC Structure 
![](ss-1.png)

### Architecture Flow

```text
                    Internet Users
                         |
                      HTTP 80
                         |
                   Internet Gateway
                         |
                    Public Subnet
                    Web Tier (EC2)
                    SG: Web-SG
                         |
             Approved Application Port
                         |
                  Private Subnet
              Application Tier (EC2)
                    SG: App-SG
                         |
                     MySQL 3306
                         |
                  Private Subnets
                    RDS MySQL
                    SG: DB-SG
```

## 4. AWS Infrastructure Configuration

| Resource | Configuration |
|---|---|
| VPC | Existing custom VPC from Task 1 |
| Web Tier | Public subnet |
| Application Tier | Private subnet |
| Database Tier | Private subnets |
| Web EC2 | Publicly accessible |
| Application EC2 | Private |
| RDS MySQL | Private |
| Web Security Group | Web-SG |
| Application Security Group | App-SG |
| Database Security Group | DB-SG |
| Web Port | TCP 80 |
| Application Port | Task-approved port |
| Database Port | TCP 3306 |

## 5. Implementation Steps

### Step 1: Extend the Existing VPC

Use the VPC created in Task 1.

Identify the following logical tiers:

- Web tier – Public subnet.
- Application tier – Private subnet.
- Database tier – Private subnets.

### Step 2: Launch Application EC2 Instance

- Launch a second EC2 instance.
- Select the private application subnet.
- Disable public IP assignment.
- Attach the application-tier security group.
- Use the instructor-approved management method, such as AWS Systems Manager Session Manager.

### Screenshot 1 : Launched EC2 instanes in three tier (web-server, app-server, db-server) 
![](ss-2.png)

### Step 3: Create Web Security Group

Create a security group named `Web-SG`.

Inbound rules:

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |
| SSH | 22 | Restricted IP, if approved |

Outbound rules should allow the required communication to the application tier and any approved supporting services.

### Step 4: Create Application Security Group

Create a security group named `App-SG`.

Inbound rules:

| Type | Port | Source |
|---|---|---|
| Application Traffic | Task-approved port | Web-SG |

The application instance must not accept application traffic directly from the internet.

### Step 5: Create Database Security Group

Create a security group named `DB-SG`.

Inbound rules:

| Type | Port | Source |
|---|---|---|
| MySQL/Aurora | 3306 | App-SG |

Remove unnecessary access from the Web-SG.

The database should accept MySQL connections only from the application-tier security group.

### Step 6: Configure Tier Communication

Configure security groups to allow communication as follows:

- Internet users → Web tier on TCP 80.
- Web tier → Application tier on the task-approved application port.
- Application tier → Database tier on TCP 3306.

Direct internet access to the application and database tiers must not be allowed.

### Screenshot 1 : Communication between three tiers using bastion host and also outbound access of internet
![](ss-3.jpeg)



### Step 7: Configure Outbound Internet Access if Required

If the private application instance requires internet access for package installation, use the instructor-approved NAT Gateway arrangement.

Alternatively, use preconfigured installation packages.

The application instance should not receive a public IP address merely to obtain outbound internet access.

## 6. Security Group Configuration Summary

### Web-SG

| Direction | Protocol | Port | Source/Destination |
|---|---|---|---|
| Inbound | TCP | 80 | Internet (0.0.0.0/0) |
| Inbound | TCP | 22 | Restricted IP, if approved |
| Outbound | TCP | Application port | App-SG, if explicitly configured |

### App-SG

| Direction | Protocol | Port | Source/Destination |
|---|---|---|---|
| Inbound | TCP | Application port | Web-SG |
| Outbound | TCP | 3306 | DB-SG |

### DB-SG

| Direction | Protocol | Port | Source/Destination |
|---|---|---|---|
| Inbound | TCP | 3306 | App-SG |

## 7. Testing and Validation

| Test | Expected Result |
|---|---|
| Access web tier through public IP | Successful |
| Access application EC2 directly from internet | Blocked |
| Web tier communicates with application tier | Allowed on approved port |
| Application tier connects to RDS | Allowed on TCP 3306 |
| Web tier connects directly to RDS | Blocked |
| Internet connects directly to RDS | Blocked |
| Application EC2 has public IP | No |
| RDS public accessibility | Disabled |



## 8. Expected Outcome

- Internet users can access the web tier.
- Web tier communicates with the private application tier.
- Application tier communicates with the private RDS database.
- The application EC2 instance is not directly accessible from the internet.
- RDS is not publicly accessible.
- Unauthorized communication between tiers is blocked.
- The infrastructure follows a secure three-tier architecture.

## 9. AWS Services Used

- Amazon VPC
- Amazon EC2
- Amazon RDS MySQL
- Internet Gateway
- NAT Gateway (if approved and required)
- Security Groups
- Route Tables
- AWS Systems Manager Session Manager (if approved)

---

**Project:** Secure Three-Tier AWS Architecture

**Participant:** Sanika Satish Yadav

**Competition Task:** TASK 2
