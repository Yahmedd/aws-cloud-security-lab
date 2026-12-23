# AWS Cloud Security Lab

A hands-on AWS security project focused on designing, deploying, securing, monitoring, and auditing a resilient multi-tier cloud architecture.

The lab combines network segmentation, HTTPS delivery, web application protection, centralized monitoring, audit logging, secrets management, and high availability.

## Architecture

![AWS Security Architecture](assets/architecture.png)

### Core AWS Services

- **Networking:** VPC, public/private subnets, Internet Gateway, NAT Gateway
- **Compute:** Amazon EC2, Auto Scaling
- **Traffic Management:** Application Load Balancer, Route 53, CloudFront
- **Security:** AWS WAF, IAM, ACM, Secrets Manager
- **Storage:** Amazon S3
- **Monitoring & Auditing:** CloudWatch, CloudTrail
- **Threat Detection:** GuardDuty

## Security Architecture

The environment follows a layered defense-in-depth approach:

- Public-facing traffic is delivered over **HTTPS**
- **Route 53** provides DNS resolution
- **CloudFront** provides edge distribution
- **AWS WAF** filters malicious web traffic
- **AWS Certificate Manager (ACM)** manages TLS certificates
- Workloads are separated across **public and private subnets**
- Application traffic is distributed through an **Application Load Balancer**
- **Auto Scaling** improves availability and resilience
- Sensitive application data is handled through **AWS Secrets Manager**
- **CloudWatch** provides operational visibility
- **CloudTrail** records AWS API activity for auditing and investigation
- **GuardDuty** provides managed threat detection

## Secure Web Deployment

The application was exposed through a secured HTTPS endpoint using Route 53, ACM, and AWS networking services.

![Secure HTTPS Deployment](assets/secure-web-traffic.png)

## Web Application Firewall

AWS WAF was configured to inspect incoming web traffic and enforce filtering rules against malicious requests.

Over 24 hours on 27 November 2025, the WAF blocked 523 of 730 requests. The blocked traffic included our SQL injection tests and automated scanners from the internet looking for known weak pages. Normal visitors could still browse and order.

![AWS WAF Validation](assets/waf-validation.png)

## Monitoring

Amazon CloudWatch was used to monitor infrastructure and security-related metrics, including compute utilization, network activity, and WAF traffic.

![CloudWatch Monitoring](assets/cloudwatch-monitoring.png)

## High Availability

The application tier was placed behind an Application Load Balancer with multiple healthy targets and Auto Scaling capabilities.

This architecture reduces reliance on a single application instance and improves service resilience.

![Load Balancer Health](assets/load-balancer-health.png)

## Audit & Traceability

AWS CloudTrail was enabled to record AWS API activity and administrative events.

This provides an audit trail for actions such as instance creation, target registration, resource modification, and infrastructure changes.

![CloudTrail Auditing](assets/cloudtrail-auditing.png)

## Security Controls Implemented

| Area | Controls |
|---|---|
| Network Security | VPC segmentation, public/private subnets, security groups |
| Identity | IAM and least-privilege access principles |
| Web Security | AWS WAF |
| Encryption | HTTPS/TLS with AWS Certificate Manager |
| Secrets Management | AWS Secrets Manager |
| Monitoring | Amazon CloudWatch |
| Auditing | AWS CloudTrail |
| Threat Detection | Amazon GuardDuty |
| Availability | Application Load Balancer and Auto Scaling |
| Edge & DNS | CloudFront and Route 53 |
| Storage Security | Amazon S3 security controls |

## What This Project Demonstrates

- Designing a secure multi-tier AWS architecture
- Applying defense-in-depth in a cloud environment
- Securing internet-facing workloads
- Implementing network segmentation
- Configuring HTTPS and certificate management
- Deploying web application firewall controls
- Monitoring cloud infrastructure and security events
- Maintaining an AWS audit trail
- Designing for availability and scalability
- Applying practical cloud security controls

## Repository Structure

```text
aws-cloud-security-lab/
├── README.md
├── SECURITY.md
├── .gitignore
└── assets/
    ├── architecture.png
    ├── secure-web-traffic.png
    ├── waf-validation.png
    ├── cloudwatch-monitoring.png
    ├── load-balancer-health.png
    └── cloudtrail-auditing.png
```

## Security Notice

All screenshots included in this repository have been sanitized for public release. Account identifiers, credentials, sensitive resource information, and private infrastructure details have been removed.

This repository documents a controlled educational AWS security lab and does not contain production credentials or secrets.
