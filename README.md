<a href="https://pavantrivedi.github.io">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner.svg" alt="Pavan Trivedi, Senior DevOps Engineer. I make deployments boring. Seven projects, one delivery pipeline: provision, build and scan, deliver, harden, observe, serve models." width="100%">
</picture>
</a>

[pavantrivedi.github.io](https://pavantrivedi.github.io) · [LinkedIn](https://www.linkedin.com/in/pavan-trivedi-85052818b/) · [pavantrivedi2001@gmail.com](mailto:pavantrivedi2001@gmail.com)

Senior DevOps engineer in Ahmedabad, India. 4+ years building and running cloud platforms on **Azure** and
**AWS**: AKS, Terraform, Azure DevOps and GitHub Actions pipelines, and monitoring that pages on symptoms
instead of noise.

- **Infynno Solutions**, Senior DevOps Engineer, June 2026 to now
- **Freelance** DevOps engineer, October 2025 to June 2026
- **CAXSOL**, until October 2025: cut deployment time by 60% with Azure DevOps CI/CD and moved AKS releases
  to blue-green with zero downtime
- Earlier: Biztech and Zyapaar

### Proven in CI, not just described

<a href="https://github.com/pavantrivedi/observability-stack">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pavantrivedi/observability-stack/main/docs/assets/grafana-dark.png">
  <img src="https://raw.githubusercontent.com/pavantrivedi/observability-stack/main/docs/assets/grafana-light.png" alt="Grafana dashboard of the observability stack, photographed by CI from a live run: targets up, firing alerts, probe availability, error budget burn rate, CPU, memory, disk and probe latency." width="100%">
</picture>
</a>

<sub>Photographed by a GitHub Actions workflow after the stack had run for ten minutes. No mock-ups on this page.</sub>

| What a pipeline proved | Evidence |
| --- | --- |
| A self-hosted model served real prompts under load and met its latency SLO (p95 2.55 s against a 20 s gate, 0 errors in 106 requests) | [llm-inference-platform](https://github.com/pavantrivedi/llm-inference-platform#measured-in-ci) |
| Trivy found 3 HIGH CVEs in a base image and failed the build, so the image was never pushed | [cicd-pipelines](https://github.com/pavantrivedi/cicd-pipelines#the-gate-in-action) |
| A server baseline converged a fresh Ubuntu machine, then a second run changed nothing (`changed=0`) | [ansible-server-baseline](https://github.com/pavantrivedi/ansible-server-baseline#proof-of-idempotence) |
| Alert rules passed unit tests with promtool, and a test page travelled from Alertmanager to the on-call receiver | [observability-stack](https://github.com/pavantrivedi/observability-stack) |

### Projects

| Project | What CI checks on every push | Status |
| --- | --- | --- |
| [**azure-aks-landing-zone**](https://github.com/pavantrivedi/azure-aks-landing-zone)<br>Hub-and-spoke Azure landing zone: AKS behind App Gateway WAF, private-only data tier, Azure Policy, budget alerts, Azure DevOps promotion over OIDC | Formatted, validated, linted with TFLint and scanned with Checkov | [![ci](https://github.com/pavantrivedi/azure-aks-landing-zone/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/pavantrivedi/azure-aks-landing-zone/actions/workflows/terraform-ci.yml) |
| [**llm-inference-platform**](https://github.com/pavantrivedi/llm-inference-platform)<br>Self-hosted LLM inference on Kubernetes behind an OpenAI-compatible gateway with API keys, rate limits, streaming and token metrics | Deploys to a Kubernetes cluster, pulls a real model and fails the build if a k6 load test misses the latency SLO | [![ci](https://github.com/pavantrivedi/llm-inference-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/llm-inference-platform/actions/workflows/ci.yml) |
| [**k8s-gitops-platform**](https://github.com/pavantrivedi/k8s-gitops-platform)<br>Hardened Helm chart, namespace guard rails and Argo CD app-of-apps | Installs on a fresh kind cluster with the restricted Pod Security Standard enforced | [![ci](https://github.com/pavantrivedi/k8s-gitops-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/k8s-gitops-platform/actions/workflows/ci.yml) |
| [**observability-stack**](https://github.com/pavantrivedi/observability-stack)<br>Prometheus, Alertmanager and Grafana with error-budget burn-rate alerts and a runbook per alert | Alert rules and routes unit-tested; the stack starts and an alert is proven to reach its receiver | [![ci](https://github.com/pavantrivedi/observability-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/observability-stack/actions/workflows/ci.yml) |
| [**aws-terraform-foundation**](https://github.com/pavantrivedi/aws-terraform-foundation)<br>Terraform modules for a VPC, load balancer and Auto Scaling group: no SSH, IMDSv2, encryption on | Formatted, validated, linted with TFLint; Checkov findings fail the build | [![ci](https://github.com/pavantrivedi/aws-terraform-foundation/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/pavantrivedi/aws-terraform-foundation/actions/workflows/terraform-ci.yml) |
| [**ansible-server-baseline**](https://github.com/pavantrivedi/ansible-server-baseline)<br>A hardened, monitored Ubuntu baseline | Converges a real Ubuntu machine, then re-runs and fails unless nothing changed | [![ci](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml) |
| [**cicd-pipelines**](https://github.com/pavantrivedi/cicd-pipelines)<br>Reusable build, scan, sign and push workflow, plus Jenkins and Azure Pipelines templates | The demo service is tested, built and scanned with Trivy; only the scanned image is pushed, then signed | [![ci](https://github.com/pavantrivedi/cicd-pipelines/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/cicd-pipelines/actions/workflows/ci.yml) |

### How I work

- **Prove it in the pipeline.** If a check matters, it runs on every change and can fail the build.
- **Secure by default.** Non-root containers, least-privilege networking, actions pinned to commit SHAs, scanned images.
- **Alert on what users feel.** Page on error budgets and real symptoms; everything else is a ticket.
- **Write down the trade-offs.** Every README says what CI proves and what it does not.

**Stack:** Azure (AKS, Key Vault, Monitor, Service Bus, Azure DevOps) · AWS (VPC, ALB, EC2 Auto Scaling, ECS,
Lambda, RDS, CloudWatch) · Kubernetes, Helm, Kustomize, Argo CD · Terraform, Ansible · GitHub Actions, Jenkins ·
Prometheus, Grafana, k6 · Trivy, Checkov, cosign · Python, Bash, PowerShell

Open to Senior DevOps, SRE and Platform roles in India, remote, or with relocation abroad, and to contract work.
