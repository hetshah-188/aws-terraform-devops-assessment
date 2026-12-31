# AWS DevOps Assessment — Architecture

## Overview

This diagram describes the AWS infrastructure deployed with Terraform in the Mumbai region (`ap-south-1`) for the October 2026 assessment. The hosted demo was taken offline after verification to avoid recurring AWS charges. It is not a currently running application.

## Architecture Diagram

```mermaid
flowchart TB
    U[Internet Users]
    DNS[Former demo domain: devops.life4u.me]
    ALB[Application Load Balancer<br/>HTTPS :443<br/>HTTP to HTTPS Redirect]
    ACM[AWS Certificate Manager]
    ASG[EC2 Auto Scaling Group]
    EC2[EC2 Instances<br/>Private App Subnets<br/>Nginx]
    NAT[NAT Gateway]
    IGW[Internet Gateway]
    RDS[(RDS MySQL<br/>Private DB Subnets)]
    SM[AWS Secrets Manager]
    S3A[(S3 App Storage)]
    S3L[(S3 ALB Access Logs)]

    U --> DNS
    DNS --> ALB
    ACM -. TLS Certificate .-> ALB
    ALB --> EC2
    ASG -. Manages .-> EC2
    EC2 -. Configured DB access .-> RDS
    EC2 -. Authorized secret access .-> SM
    EC2 -. Intended app storage .-> S3A
    ALB -. Access Logs .-> S3L
    EC2 -. Outbound Internet .-> NAT
    NAT --> IGW
```

## Network Design

- One VPC with CIDR `10.0.0.0/16`.
- Two public subnets for internet-facing infrastructure.
- Two private application subnets for EC2 instances.
- Two private database subnets for RDS.
- Internet Gateway for public subnet connectivity.
- NAT Gateway for outbound connectivity from private application subnets.
- Security groups restrict application and database traffic.

## Request Flow

During the assessment, the original request flow was:

1. A user visited the former demo domain (`devops.life4u.me`).
2. DNS directed the request to the Application Load Balancer.
3. The ALB terminated HTTPS using the ACM certificate.
4. The ALB forwarded requests to healthy EC2 targets over HTTP.
5. Nginx served the demo application from the private EC2 instances.

## Database and Storage

- RDS MySQL is configured as a private database.
- Database credentials are stored in AWS Secrets Manager.
- An EC2 IAM role permits access to the configured database secret.
- S3 buckets provide application storage and ALB access-log storage.

**Important:** The demo page is static. The diagram shows configured infrastructure relationships and intended capabilities; it does not mean the demo application queried RDS or read Secrets Manager credentials during the deployment.

## CI Workflow

GitHub Actions performs Terraform formatting checks, initialization, and validation. Infrastructure provisioning is performed separately; the current workflow does not automatically run `terraform apply`.

## Historical deployment verification (October 2026)

- HTTPS website was accessible.
- HTTP redirected to HTTPS.
- ALB target group reported one healthy target.
- RDS was not publicly accessible.
- Terraform tracked the infrastructure resources during deployment.
- [Terraform CI completed successfully on 24 Oct 2026](https://github.com/hetshah-188/aws-terraform-devops-assessment/actions/runs/40088053733).

These results describe the assessment deployment, not current live resource status.
