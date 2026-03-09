# Enterprise Hybrid Cloud Disaster Recovery on AWS

## Project Overview

This project demonstrates the design of a **highly available Disaster Recovery (DR) architecture on AWS** integrated with an **on-premises environment** using a secure Site-to-Site VPN connection.

The architecture is designed to ensure **business continuity, high availability, and data protection** by leveraging AWS managed services and a multi-availability zone design.

---

# Architecture Diagram

![Architecture](architecture-diagram/aws-dr-architecture.png)

---

# Architecture Components

## Networking

- VPC CIDR: `10.0.0.0/16`
- Multi-AZ architecture across:
  - AZ-a
  - AZ-b

### Public Subnets
- 10.0.2.0/24
- 10.0.4.0/24

### Private Subnets
- 10.0.1.0/24
- 10.0.3.0/24

### Connectivity
- Internet Gateway
- NAT Gateway
- Site-to-Site VPN to On-Premises

---

# Compute Layer

### Web Tier
- Windows Web Servers
- Hosted in Public Subnets
- Traffic distributed via Load Balancer

### Application Tier
- Windows Application Servers
- Linux API Servers
- Hosted in Private Subnets

---

# Database Layer

- Amazon RDS for SQL Server
- Secure access from application servers only
- Encrypted storage

---

# Storage Layer

### Amazon S3
- Shared storage
- Versioning enabled
- Lifecycle policies to archive old data

### Amazon EFS
- Shared file system
- Accessible from both availability zones

---

# High Availability Design

- Multi-AZ deployment
- Load balancing across instances
- Shared storage across AZs
- Route53 DNS Failover

---

# Security Architecture

- Security Groups per tier
- Least privilege IAM roles
- Encryption enabled for:
  - S3
  - EBS
  - RDS
- Secure VPN access from On-Prem

---

# Monitoring

AWS CloudWatch used for:

- Instance health monitoring
- VPN status monitoring
- Database performance
- Infrastructure alerts

---

# Disaster Recovery Strategy

## Failover

1. Mount EFS or restore data from S3
2. Update Route53 DNS records
3. Redirect traffic to AWS web servers

## Failback

1. Replicate data back to On-Prem
2. Switch DNS routing
3. Disable DR resources

---

# Cost Estimation

Estimated monthly cost using AWS Pricing Calculator:

**~ $760 / month**

Services included:

- EC2 Instances
- RDS SQL Server
- Amazon S3
- Amazon EFS

---

# Skills Demonstrated

- AWS Architecture Design
- Disaster Recovery Planning
- Hybrid Cloud Infrastructure
- Networking & VPC Design
- Security Architecture
- Cost Estimation

---

# Author

Saged Salah

Cloud & DevOps Engineer
