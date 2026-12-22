<a href="https://pavantrivedi.github.io">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner.svg" alt="Pavan Trivedi, Senior DevOps Engineer. I make deployments boring. Seven projects, one delivery pipeline: provision, build and scan, deliver, harden, observe, serve models." width="100%">
</picture>
</a>

<p align="center">
<a href="https://pavantrivedi.github.io"><img src="https://img.shields.io/badge/Portfolio-pavantrivedi.github.io-14213d?style=for-the-badge" alt="Portfolio" height="28"></a> <a href="https://www.linkedin.com/in/pavan-trivedi-85052818b/"><img src="https://img.shields.io/badge/LinkedIn-Pavan_Trivedi-0A66C2?style=for-the-badge" alt="LinkedIn" height="28"></a> <a href="mailto:pavantrivedi2001@gmail.com"><img src="https://img.shields.io/badge/Email-pavantrivedi2001%40gmail.com-1f883d?style=for-the-badge" alt="Email" height="28"></a>
</p>

Senior DevOps engineer in Ahmedabad, India, currently at Infynno Solutions. 4+ years building and running
cloud platforms on **Azure** and **AWS**: AKS and EKS, Terraform, Azure DevOps and GitHub Actions pipelines,
and monitoring that pages the right person. At CAXSOL I cut deployment time by 60% with Azure DevOps CI/CD
and moved AKS releases to blue-green with zero downtime.

### Projects

Every project is tested by CI on every push, and every README says what it does not do yet. The badges are live.

| Project | What CI checks on every push | Status |
| --- | --- | --- |
| [**azure-aks-landing-zone**](https://github.com/pavantrivedi/azure-aks-landing-zone)<br>Hub-and-spoke Azure landing zone: AKS behind App Gateway WAF, private-only data tier, Azure Policy, budget alerts, Azure DevOps promotion over OIDC | Formatted, validated, linted with TFLint and scanned with Checkov | [![ci](https://github.com/pavantrivedi/azure-aks-landing-zone/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/pavantrivedi/azure-aks-landing-zone/actions/workflows/terraform-ci.yml) |
| [**llm-inference-platform**](https://github.com/pavantrivedi/llm-inference-platform)<br>Self-hosted LLM inference on Kubernetes behind an OpenAI-compatible gateway with API keys, rate limits and token metrics | Deploys to a Kubernetes cluster, pulls a real model and fails the build if a k6 load test misses the latency SLO | [![ci](https://github.com/pavantrivedi/llm-inference-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/llm-inference-platform/actions/workflows/ci.yml) |
| [**k8s-gitops-platform**](https://github.com/pavantrivedi/k8s-gitops-platform)<br>Hardened Helm chart, namespace guard rails and Argo CD app-of-apps | Installs on a fresh kind cluster with the restricted Pod Security Standard enforced | [![ci](https://github.com/pavantrivedi/k8s-gitops-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/k8s-gitops-platform/actions/workflows/ci.yml) |
| [**observability-stack**](https://github.com/pavantrivedi/observability-stack)<br>Prometheus, Alertmanager and Grafana with error-budget burn-rate alerts and a runbook per alert | Alert rules unit-tested with promtool; the stack starts and an alert is proven to reach its receiver | [![ci](https://github.com/pavantrivedi/observability-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/observability-stack/actions/workflows/ci.yml) |
| [**aws-terraform-foundation**](https://github.com/pavantrivedi/aws-terraform-foundation)<br>Terraform modules for a VPC, load balancer and Auto Scaling group: no SSH, IMDSv2, encryption on | Formatted, validated, linted with TFLint and scanned with Checkov | [![ci](https://github.com/pavantrivedi/aws-terraform-foundation/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/pavantrivedi/aws-terraform-foundation/actions/workflows/terraform-ci.yml) |
| [**ansible-server-baseline**](https://github.com/pavantrivedi/ansible-server-baseline)<br>A hardened, monitored Ubuntu baseline that refuses to lock you out | Converges a real Ubuntu machine, then re-runs and fails unless nothing changed | [![ci](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml) |
| [**cicd-pipelines**](https://github.com/pavantrivedi/cicd-pipelines)<br>Reusable build, scan and push workflow, plus Jenkins and Azure Pipelines templates | The demo service is tested, built and scanned with Trivy; vulnerable images never reach the registry | [![ci](https://github.com/pavantrivedi/cicd-pipelines/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/cicd-pipelines/actions/workflows/ci.yml) |

### Toolbox

<p>
<img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure" height="28"> <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" height="28"> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" height="28"> <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" height="28"> <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm" height="28"> <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="Argo CD" height="28"> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" height="28"> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" height="28"> <img src="https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white" alt="Azure DevOps" height="28"> <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible" height="28"> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" height="28"> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" height="28"> <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" height="28"> <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" height="28">
</p>

Also: Key Vault, Azure Monitor, EKS, ECS, Lambda, RDS, CloudWatch, Kustomize, Trivy, Checkov, k6, PowerShell.

### How I work

- **Prove it in the pipeline.** If a check matters, it runs on every change.
- **Secure by default.** Non-root containers, least-privilege networking, pinned versions, scanned images.
- **Alert on what users feel.** Page on error budgets and real symptoms; everything else is a ticket.
- **Write down the trade-offs.** Knowing the limits is part of the engineering.

Open to Senior DevOps, SRE and Platform roles in Ahmedabad, Pune or Bengaluru.
