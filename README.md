# Hi, I'm Pavan Trivedi 👋

**Senior DevOps Engineer** · Gujarat, India · Infynno Solutions

I design and run cloud infrastructure and delivery pipelines on **AWS and Azure**: infrastructure as code with Terraform, containers on Docker and Kubernetes (Helm), and CI/CD that ships safely and repeatably.

My focus is making deployments boring: versioned, reviewed, scanned, and easy to roll back.

## How I ship

```mermaid
flowchart LR
    A[Pull request] --> B[Format, lint, validate]
    B --> C[Unit tests]
    C --> D[Build image]
    D --> E[Vulnerability scan]
    E -->|clean| F[Push to registry]
    E -->|HIGH / CRITICAL| X[Fail the build]
    F --> G[Deploy: dev → staging → prod]
```

## What I work with

| Area | Tools |
|---|---|
| Cloud | AWS, Azure |
| Infrastructure as code | Terraform, CloudFormation |
| Containers and orchestration | Docker, Kubernetes (EKS / AKS), Helm |
| CI/CD | GitHub Actions, Jenkins, Azure Pipelines |
| Quality and security | SonarQube, Trivy, Checkov, TFLint |
| Hosting and deployment | AWS Amplify, Dokploy |
| Scripting | Bash, Python |

## Featured projects

| Project | What it shows |
|---|---|
| [aws-terraform-foundation](https://github.com/pavantrivedi/aws-terraform-foundation) | Modular Terraform: VPC, ALB and an Auto Scaling group with no SSH, IMDSv2 and encrypted volumes, plus a CI pipeline that formats, validates, lints and scans every change |
| [cicd-pipelines](https://github.com/pavantrivedi/cicd-pipelines) | A reusable build → scan → push workflow for GitHub Actions, with equivalent Jenkins and Azure Pipelines templates |
| [jenkins-sonarqube-docker](https://github.com/pavantrivedi/jenkins-sonarqube-docker) | Jenkins and SonarQube running in Docker for a code-quality gate |

## Get in touch

- LinkedIn: <https://www.linkedin.com/in/YOUR-HANDLE>
- Email: pavantrivedi2001@gmail.com

<sub>Open to Senior DevOps / Platform roles. I'm always learning, especially around Kubernetes platforms, GitOps and observability.</sub>
