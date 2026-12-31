# AWS DevOps Infrastructure Assessment

**Infrastructure as Code | AWS Networking & Security | Terraform CI**

[![Terraform CI](https://github.com/hetshah-188/aws-terraform-devops-assessment/actions/workflows/terraform.yml/badge.svg)](https://github.com/hetshah-188/aws-terraform-devops-assessment/actions/workflows/terraform.yml)

An end-to-end cloud infrastructure assessment that I deployed in AWS Mumbai (`ap-south-1`) using Terraform. It demonstrates secure network design, automated infrastructure provisioning, EC2 Auto Scaling, HTTPS load balancing, and continuous integration with GitHub Actions.

> **Demo status:** The AWS demo was taken offline after assessment to avoid recurring hosting charges. The architecture, configuration and historical verification results remain available below. No running AWS environment is required to review this project.

**Review the project:** [Architecture details](docs/architecture.md) · [Successful Terraform CI run (24 Oct 2026)](https://github.com/hetshah-188/aws-terraform-devops-assessment/actions/runs/40088053733) · [Deployment guide](BEGINNER_GUIDE.md) · [Demo source](app/index.html)

## Architecture

```mermaid
flowchart TB
    User["Internet users"] --> DNS["Domain / DNS"]
    DNS --> ALB
    ACM["AWS Certificate Manager"] -. "TLS certificate" .-> ALB
    subgraph VPC["AWS Mumbai VPC • 2 availability zones"]
      subgraph PUBLIC["Public subnets"]
        ALB["Application Load Balancer • 80 → 443"]
        NAT["NAT Gateway"]
        IGW["Internet Gateway"]
      end
      subgraph APP["Private application subnets"]
        ASG["EC2 Auto Scaling Group"]
        EC2["EC2 • Amazon Linux 2023 / Nginx"]
        ASG -. "Manages" .-> EC2
      end
      subgraph DB["Private database subnets"]
        RDS[("Amazon RDS MySQL")]
      end
      ALB -->|"HTTP / health checks"| EC2
      EC2 -. "Outbound traffic" .-> NAT
      NAT --> IGW
      EC2 -. "Configured DB access" .-> RDS
    end
    EC2 -. "Scoped IAM access" .-> SM["Secrets Manager"]
    ALB -. "Access logs" .-> S3["Private S3 buckets"]
```

The static Nginx demo was served from private EC2 instances through the public load balancer. RDS, Secrets Manager and S3 were provisioned as supporting infrastructure; the static page did not query RDS or retrieve secrets.

## What I implemented

| Area | Implementation |
| --- | --- |
| Infrastructure as Code | Terraform configuration for AWS resources and dependencies |
| Networking | VPC, public and private subnets across two availability zones, route tables, Internet Gateway and NAT Gateway |
| Compute | EC2 launch template, Nginx bootstrapping via user data, Auto Scaling Group (1 desired, up to 2) |
| Traffic & TLS | Application Load Balancer, target groups, health checks, HTTP-to-HTTPS redirect and ACM certificate |
| Data & security | Private RDS MySQL, AWS Secrets Manager, IAM instance role, restrictive security groups |
| Storage & logging | Private S3 buckets for application storage and ALB access logs |
| CI | GitHub Actions checks Terraform formatting, initialization and validation |

## Deployment evidence

The following checks were completed during the October 2026 AWS deployment. These are historical results, not current live service status.

| Verification | Result during deployment |
| --- | --- |
| HTTPS application URL | Accessible |
| HTTP-to-HTTPS redirect | Working |
| ALB target health | One healthy target |
| Auto Scaling Group | Desired capacity reached |
| RDS MySQL | Available and private |
| S3 | Application and log buckets created |
| GitHub Actions Terraform CI | [Passed (24 Oct 2026)](https://github.com/hetshah-188/aws-terraform-devops-assessment/actions/runs/40088053733) |

## CI workflow

The [GitHub Actions workflow](.github/workflows/terraform.yml) runs on relevant pushes and pull requests and can also be triggered manually.

1. Check Terraform formatting.
2. Initialize providers without a remote backend.
3. Validate Terraform configuration.

This is automated **CI validation**, not automated deployment. I performed infrastructure provisioning separately using Terraform. The public CI run verifies those three configuration checks.

## Security and cost awareness

- Private application and database tiers; security groups limit traffic between tiers.
- TLS terminates at the ALB using AWS Certificate Manager.
- Encrypted private RDS storage and S3 public-access blocks.
- An IAM role scoped to the configured database secret.
- Single NAT Gateway and a single desired EC2 instance to limit demo costs.
- After verification, the hosted demo was taken offline to avoid recurring charges. Always confirm resource cleanup in AWS Billing after a deployment; never commit credentials, Terraform state, or saved plan files.

## Repository structure

```text
.github/workflows/terraform.yml     # Terraform CI
app/index.html                      # Static Nginx demo
docs/architecture.md                # Architecture and request flow
terraform/                          # AWS infrastructure configuration
BEGINNER_GUIDE.md                    # Setup, deployment and cleanup guide
README.md
```

## Review locally (no AWS hosting needed)

Open [app/index.html](app/index.html) in a browser to view the static demo source locally, or review the architecture and the successful CI run above. The local HTML preview is not a live AWS deployment.

With Terraform installed, you can also check the configuration without provisioning cloud resources:

```bash
cd terraform
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

See the [deployment guide](BEGINNER_GUIDE.md) for full provisioning steps. Running `terraform apply` may create billable AWS resources.

## Future improvements

- Authenticate a future deployment pipeline using GitHub Actions OIDC.
- Use a remote encrypted Terraform state backend with locking.
- Add multi-AZ NAT Gateways where the availability requirements justify the cost.
- Add monitoring, alerting and automated application tests.
- Integrate the demo application with RDS if database functionality is required.

---

**Het Shah** · AWS Certified Cloud Practitioner · [GitHub](https://github.com/hetshah-188) · [LinkedIn](https://www.linkedin.com/in/hetshah188)
