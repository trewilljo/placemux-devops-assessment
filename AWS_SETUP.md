````markdown
# Placemux DevOps Assessment – AWS Infrastructure Setup

## 1. Project Overview

This project demonstrates a secure and beginner-friendly AWS infrastructure setup designed for hosting the Placemux backend application. The architecture focuses on proper network separation, secure communication, monitoring, and Infrastructure-as-Code practices using Terraform.

The infrastructure is designed to simulate a production-oriented backend environment while keeping the setup lightweight and easy to manage.

### Main Components Included

- Custom VPC
- Public and Private Subnets
- EC2 Instance for Node.js Backend
- Amazon RDS PostgreSQL
- Application Load Balancer
- Route53 DNS Configuration
- CloudWatch Monitoring
- Security Groups
- Terraform Configuration Files

---

# 2. Infrastructure Architecture

```text
User
   ↓
Route53
   ↓
Application Load Balancer
   ↓
EC2 Node.js Backend
   ↓
RDS PostgreSQL Database
```

The backend application is hosted on an EC2 instance inside the public subnet, while the PostgreSQL database is securely isolated inside the private subnet.

This architecture improves:
- Security
- Scalability
- Traffic management
- Monitoring
- Infrastructure organization

---

# 3. AWS Services Used

| AWS Service | Purpose |
|---|---|
| VPC | Creates a private network environment |
| Public Subnet | Hosts internet-facing services |
| Private Subnet | Secures backend database resources |
| EC2 | Runs Node.js backend application |
| RDS PostgreSQL | Stores application data securely |
| Load Balancer | Distributes incoming traffic |
| Route53 | Handles DNS and domain routing |
| CloudWatch | Monitors infrastructure health |
| Security Groups | Controls network access |
| Terraform | Defines infrastructure using code |

---

# 4. VPC and Network Configuration

A custom VPC is created using the CIDR block:

```text
10.0.0.0/16
```

The infrastructure is divided into separate subnets for better security and resource organization.

## Subnet Configuration

| Subnet Type | CIDR Block | Purpose |
|---|---|---|
| Public Subnet | 10.0.1.0/24 | Load Balancer and EC2 |
| Private Subnet | 10.0.2.0/24 | PostgreSQL Database |

The private subnet prevents direct internet access to the database layer.

---

# 5. EC2 Backend Setup

Amazon EC2 is used to host the Node.js backend application.

### Recommended Configuration

| Configuration | Value |
|---|---|
| Operating System | Ubuntu Server |
| Instance Type | t2.micro |
| Application Port | 3000 |

### Basic Server Setup

```bash
sudo apt update
sudo apt install nodejs npm -y
node -v
npm -v
```

### Application Deployment

```bash
git clone <repository-url>
cd <project-folder>
npm install
npm start
```

The EC2 instance receives traffic only through the Application Load Balancer.

---

# 6. RDS PostgreSQL Setup

Amazon RDS PostgreSQL is used as the managed database service.

### Database Configuration

| Configuration | Value |
|---|---|
| Engine | PostgreSQL |
| Instance Type | db.t3.micro |
| Public Access | Disabled |
| Port | 5432 |
| Backup | Enabled |

The database is deployed inside the private subnet and only accepts traffic from the EC2 backend instance.

This improves:
- Database security
- Controlled backend communication
- Data protection

---

# 7. Security Group Configuration

Security Groups are used as virtual firewalls to control traffic between AWS resources.

---

## Load Balancer Security Group

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

Allows public web traffic.

---

## EC2 Security Group

| Type | Port | Source |
|---|---|---|
| SSH | 22 | Trusted IP Only |
| Application Traffic | 3000 | Load Balancer Security Group |

SSH access is restricted to improve security.

---

## RDS Security Group

| Type | Port | Source |
|---|---|---|
| PostgreSQL | 5432 | EC2 Security Group Only |

The database only accepts traffic from the backend server.

---

# 8. DNS and HTTPS Configuration

Amazon Route53 is used to map the domain to the Application Load Balancer.

### Example

```text
api.placemux.com → Application Load Balancer
```

HTTPS support can be enabled using AWS Certificate Manager (ACM).

### HTTPS Workflow

1. Generate SSL certificate using ACM
2. Validate domain using Route53
3. Attach SSL certificate to Load Balancer
4. Redirect HTTP traffic to HTTPS

This ensures encrypted communication between users and the application.

---

# 9. Monitoring and Logging

Amazon CloudWatch is used for infrastructure monitoring and alarm management.

### Recommended CloudWatch Alarms

- EC2 CPU utilization above 80%
- EC2 status check failure
- RDS CPU utilization above 80%
- Low database storage
- Application health check failure

CloudWatch helps improve:
- Infrastructure visibility
- Reliability
- Issue detection
- Operational monitoring

---

# 10. Backup Strategy

Automated database backups are enabled to improve disaster recovery and data protection.

| Setting | Configuration |
|---|---|
| Backup Retention | 7 Days |
| Backup Type | Automated Daily Backup |
| Final Snapshot | Enabled Before Deletion |

Backups help recover application data during accidental failures or infrastructure issues.

---

# 11. Terraform Usage

Terraform is used to demonstrate Infrastructure-as-Code (IaC) practices.

Infrastructure resources such as:
- VPC
- Subnets
- EC2
- Security Groups
- RDS

are defined inside the `terraform/` directory using Terraform configuration files.

### Common Terraform Commands

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Due to AWS account limitations and local environment constraints, this project contains deployment-ready Terraform configuration and architecture documentation without live infrastructure deployment.

---

# 12. Security Best Practices Implemented

The following security measures are included in this architecture:

- Database deployed inside private subnet
- RDS public access disabled
- Restricted SSH access
- Controlled Security Group rules
- HTTPS support planned
- CloudWatch monitoring enabled
- Automated backups enabled
- Least privilege access followed

These practices improve infrastructure reliability and reduce unnecessary exposure.

---

# 13. Conclusion

This project demonstrates a structured and secure AWS infrastructure setup for hosting the Placemux backend application using core DevOps and cloud engineering concepts.

The architecture follows industry-standard practices such as network isolation, controlled access management, infrastructure monitoring, backup planning, and Infrastructure-as-Code implementation using Terraform.

The overall design focuses on:
- Security
- Maintainability
- Scalability
- Reliability
- Organized cloud deployment practices
````
