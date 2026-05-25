# Security Group Configuration

This document explains the security group rules used in the Placemux AWS infrastructure setup.

Security Groups act as virtual firewalls in AWS. They control inbound and outbound traffic for resources such as Load Balancers, EC2 instances, and RDS databases.

The infrastructure uses separate security groups to improve security and maintain controlled communication between resources.

---

# 1. Load Balancer Security Group

The Application Load Balancer is publicly accessible and receives incoming user traffic from the internet.

## Allowed Rules

| Type | Port | Source | Purpose |
|---|---|---|---|
| HTTP | 80 | 0.0.0.0/0 | Allow web traffic |
| HTTPS | 443 | 0.0.0.0/0 | Allow secure encrypted traffic |

### Notes

- HTTP allows normal web requests.
- HTTPS provides encrypted communication using SSL/TLS certificates.
- The Load Balancer forwards traffic to the EC2 backend server.

---

# 2. EC2 Security Group

The EC2 instance hosts the Node.js backend application.

This security group only allows controlled access from trusted sources.

## Allowed Rules

| Type | Port | Source | Purpose |
|---|---|---|---|
| SSH | 22 | Trusted IP Only | Secure server administration |
| Application Traffic | 3000 | Load Balancer Security Group | Backend application access |

### Notes

- SSH access is restricted for better security.
- The backend application only accepts traffic from the Load Balancer.
- Direct public access to the application server is minimized.

---

# 3. RDS Security Group

The PostgreSQL database is deployed inside the private subnet.

The database should never be publicly accessible.

## Allowed Rules

| Type | Port | Source | Purpose |
|---|---|---|---|
| PostgreSQL | 5432 | EC2 Security Group Only | Allow backend database communication |

### Notes

- Only the EC2 backend server can communicate with the database.
- Public internet access is disabled.
- This improves database protection and reduces exposure.

---

# 4. Security Best Practices Followed

The following security practices are implemented in this infrastructure:

- Database deployed inside private subnet
- RDS public access disabled
- Restricted SSH access
- Security Group based traffic filtering
- HTTPS support planned
- Principle of least privilege followed
- Controlled backend-to-database communication

These configurations help improve infrastructure security and reduce unnecessary exposure to public traffic.

---

# 5. Traffic Flow Summary

```text
User
   ↓
Load Balancer
   ↓
EC2 Backend Server
   ↓
RDS PostgreSQL Database
```

Traffic is filtered at every layer using dedicated security groups to maintain controlled and secure communication between infrastructure components.