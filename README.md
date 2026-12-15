# Hi, I'm Pavan Trivedi

**Senior DevOps Engineer** · Gujarat, India · Infynno Solutions

🌐 **Portfolio:** [pavantrivedi.github.io](https://pavantrivedi.github.io)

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
| Configuration management | Ansible |
| Containers and orchestration | Docker, Kubernetes (EKS / AKS), Helm |
| GitOps | Argo CD, Kustomize |
| CI/CD | GitHub Actions, Jenkins, Azure Pipelines |
| Observability | Prometheus, Alertmanager, Grafana, k6 |
| AI infrastructure | Ollama, OpenAI-compatible gateways, LLM serving on Kubernetes |
| Quality and security | Trivy, Checkov, TFLint |
| Hosting and deployment | AWS Amplify, Dokploy |
| Scripting | Bash, Python |

## Featured projects

Every project below is deployed and tested by CI on each push, so a green badge means it works, not just that it compiles.


| Project | What it shows |
|---|---|
| [llm-inference-platform](https://github.com/pavantrivedi/llm-inference-platform) | Self-hosted LLM inference on Kubernetes, run like a production service. An OpenAI-compatible gateway adds API keys, per-client rate limits and token-level metrics in front of Ollama. CI deploys it to a cluster, sends real prompts and fails the build if a k6 load test misses the latency SLO |
| [k8s-gitops-platform](https://github.com/pavantrivedi/k8s-gitops-platform) | A GitOps reference platform: a hardened Helm chart (restricted Pod Security, PDB, HPA, NetworkPolicy), Kustomize namespace baseline, and Argo CD app-of-apps. CI deploys it to a throwaway kind cluster on every pull request |
| [observability-stack](https://github.com/pavantrivedi/observability-stack) | Prometheus, Alertmanager and Grafana with SLO burn-rate alerting. The alert rules are unit-tested with `promtool`, every alert has a runbook, and CI proves an alert reaches its receiver |
| [aws-terraform-foundation](https://github.com/pavantrivedi/aws-terraform-foundation) | Modular Terraform: VPC, ALB and an Auto Scaling group with no SSH, IMDSv2 and encrypted volumes, plus a CI pipeline that formats, validates, lints and scans every change |
| [ansible-server-baseline](https://github.com/pavantrivedi/ansible-server-baseline) | Ansible roles for a secure, monitored Ubuntu baseline: key-only SSH with lock-out guards, default-deny firewall, fail2ban and node_exporter. CI converges a real machine, then re-runs to prove nothing changes |
| [cicd-pipelines](https://github.com/pavantrivedi/cicd-pipelines) | A reusable build → scan → push workflow for GitHub Actions, with equivalent Jenkins and Azure Pipelines templates |

## Get in touch

- Portfolio: <https://pavantrivedi.github.io>
- Email: pavantrivedi2001@gmail.com

<sub>Open to Senior DevOps / Platform roles. I'm always learning, especially around Kubernetes platforms, GitOps, observability and AI infrastructure.</sub>
