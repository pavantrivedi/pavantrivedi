<a href="https://pavantrivedi.github.io"><img src="https://pavantrivedi.github.io/assets/og.png" alt="Pavan Trivedi, Senior DevOps Engineer: I make deployments boring. Six projects, one delivery pipeline: provision, build and scan, deliver, harden, observe, serve models." width="100%"></a>

**Senior DevOps Engineer at Infynno Solutions, Gujarat, India.** I build the platforms that let teams ship to
AWS and Azure without surprises: infrastructure as code, Kubernetes, delivery pipelines, monitoring, and
self-hosted LLM inference.

Every project below is open source and **deployed and tested by CI on every push**. The badges are live.

[Portfolio](https://pavantrivedi.github.io) | [Email](mailto:pavantrivedi2001@gmail.com)

## Projects

| Project | What CI proves on every push | Status |
| --- | --- | --- |
| [**llm-inference-platform**](https://github.com/pavantrivedi/llm-inference-platform)<br>Self-hosted LLM inference on Kubernetes behind an OpenAI-compatible gateway | Deploys to Kubernetes, pulls a real model, load-tests it and fails the build if the SLO is missed. Last run: 111 requests, 0% errors, p95 2.4 s on a CPU-only runner | [![ci](https://github.com/pavantrivedi/llm-inference-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/llm-inference-platform/actions/workflows/ci.yml) |
| [**k8s-gitops-platform**](https://github.com/pavantrivedi/k8s-gitops-platform)<br>Hardened Helm chart, Kustomize baseline, Argo CD app-of-apps | Installs on a kind cluster with the `restricted` Pod Security Standard enforced; manifests and Argo CD resources schema-checked | [![ci](https://github.com/pavantrivedi/k8s-gitops-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/k8s-gitops-platform/actions/workflows/ci.yml) |
| [**observability-stack**](https://github.com/pavantrivedi/observability-stack)<br>Prometheus, Alertmanager and Grafana with SLO burn-rate alerting | Alert rules unit-tested with `promtool`; the whole stack starts and an alert is proven to reach its receiver | [![ci](https://github.com/pavantrivedi/observability-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/observability-stack/actions/workflows/ci.yml) |
| [**aws-terraform-foundation**](https://github.com/pavantrivedi/aws-terraform-foundation)<br>Terraform modules for a VPC, load balancer and Auto Scaling group | Formatted, validated, linted with TFLint and scanned with Checkov | [![ci](https://github.com/pavantrivedi/aws-terraform-foundation/actions/workflows/terraform-ci.yml/badge.svg)](https://github.com/pavantrivedi/aws-terraform-foundation/actions/workflows/terraform-ci.yml) |
| [**ansible-server-baseline**](https://github.com/pavantrivedi/ansible-server-baseline)<br>Secure, monitored Ubuntu baseline with lock-out guards | Converges a real Ubuntu machine, then re-runs and fails unless nothing changed | [![ci](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/ansible-server-baseline/actions/workflows/ci.yml) |
| [**cicd-pipelines**](https://github.com/pavantrivedi/cicd-pipelines)<br>Reusable build, scan and push workflow, plus Jenkins and Azure Pipelines templates | The demo service is tested, built and scanned with Trivy; images with fixable HIGH or CRITICAL findings never reach the registry | [![ci](https://github.com/pavantrivedi/cicd-pipelines/actions/workflows/ci.yml/badge.svg)](https://github.com/pavantrivedi/cicd-pipelines/actions/workflows/ci.yml) |

## How I work

- **Prove it in the pipeline.** If a check matters, it runs on every change. A green build should mean the thing works.
- **Secure by default.** Non-root containers, least-privilege networking, pinned versions, scanned images.
- **Alert on what users feel.** Page on error budgets and real symptoms; everything else is a ticket.
- **Write down the trade-offs.** Every project README lists what it does not do yet.

## Toolbox

**Cloud:** AWS, Azure &nbsp; **Infrastructure as code:** Terraform, Ansible, CloudFormation &nbsp;
**Kubernetes:** EKS, AKS, Helm, Kustomize, Argo CD &nbsp; **CI/CD:** GitHub Actions, Jenkins, Azure Pipelines &nbsp;
**Observability:** Prometheus, Alertmanager, Grafana, k6 &nbsp; **Security:** Trivy, Checkov, TFLint &nbsp;
**AI infrastructure:** Ollama, OpenAI-compatible gateways &nbsp; **Also:** AWS Amplify, Dokploy, Bash, Python

<sub>Open to senior DevOps, platform and SRE roles, in India or remote.</sub>
