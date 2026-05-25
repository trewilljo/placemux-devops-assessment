# Placemux DevOps Assessment

This repository contains a beginner-friendly AWS infrastructure design created for hosting the Placemux backend application securely using AWS cloud services and Terraform-based Infrastructure as Code concepts.

## Project Overview

The infrastructure is designed with a focus on:
- Secure network architecture
- Public and private subnet separation
- Backend hosting using EC2
- Managed PostgreSQL database using Amazon RDS
- Load balancing and DNS routing
- Monitoring and backup strategies
- Infrastructure automation using Terraform

---

## Architecture Flow

```text
User → Route53 → Application Load Balancer → EC2 Node.js Backend → RDS PostgreSQL
```

---

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Amazon EC2
- Amazon RDS PostgreSQL
- Application Load Balancer
- Route53
- CloudWatch
- Security Groups
- Terraform

---

## Project Structure

```text
placemux-devops-assessment/
│
├── README.md
├── AWS_SETUP.md
├── security_groups.md
├── ARCHITECTURE_DIAGRAM.png
│
└── terraform/
    ├── provider.tf
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── terraform.tfvars
```

---

## Terraform

Terraform configuration files are included inside the `terraform/` folder to demonstrate Infrastructure-as-Code practices for AWS infrastructure deployment.

Common Terraform commands:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

---

## Security Highlights

- Database deployed inside private subnet
- RDS public access disabled
- Restricted SSH access
- Security Group based traffic filtering
- HTTPS support planned
- Automated backups enabled
- CloudWatch monitoring included

---

## Note

Due to AWS account limitations and local environment constraints, this project contains deployment-ready Terraform configuration files and architecture documentation without live AWS deployment.

---

## Author

Aastha Joshi