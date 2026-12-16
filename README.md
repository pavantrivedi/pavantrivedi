### Pavan Trivedi

Senior DevOps engineer in Ahmedabad, India, currently at Infynno Solutions. 4+ years building and running
cloud platforms on **Azure** and **AWS**: AKS and EKS, Terraform, Azure DevOps and GitHub Actions pipelines,
and monitoring that pages the right person. At CAXSOL I cut deployment time by 60% with Azure DevOps CI/CD
and moved AKS releases to blue-green with zero downtime.

Each project below runs CI on every push, and each README says what it does not do yet.

- **[azure-aks-landing-zone](https://github.com/pavantrivedi/azure-aks-landing-zone)**: a hub-and-spoke
  Azure landing zone in Terraform. AKS with Entra ID and workload identity behind Application Gateway WAF,
  a private-only data tier (PostgreSQL HA, Key Vault, Service Bus on private endpoints), Azure Policy guard
  rails, budget alerts, and an Azure DevOps pipeline that promotes dev to prod through an approval gate
  over OIDC. No passwords or keys anywhere.
- **[llm-inference-platform](https://github.com/pavantrivedi/llm-inference-platform)**: self-hosted LLM
  inference on Kubernetes behind an OpenAI-compatible gateway with API keys, rate limits and token-level
  metrics. CI deploys a real model and fails the build if a load test misses the latency SLO.
- **[k8s-gitops-platform](https://github.com/pavantrivedi/k8s-gitops-platform)**: a hardened Helm chart,
  namespace guard rails and Argo CD app-of-apps, installed on a fresh cluster with Pod Security enforced on
  every push.
- **[observability-stack](https://github.com/pavantrivedi/observability-stack)**: Prometheus, Alertmanager
  and Grafana with error-budget burn-rate alerts that are unit-tested, each with a runbook.
- **[aws-terraform-foundation](https://github.com/pavantrivedi/aws-terraform-foundation)**: Terraform
  modules for a VPC, load balancer and Auto Scaling group, with no SSH and encryption on by default.
- **[ansible-server-baseline](https://github.com/pavantrivedi/ansible-server-baseline)**: a hardened,
  monitored Ubuntu baseline that refuses to lock you out and proves it is idempotent.
- **[cicd-pipelines](https://github.com/pavantrivedi/cicd-pipelines)**: a reusable build, scan and push
  workflow that keeps vulnerable images out of the registry.

**Tools I use daily:** Azure (AKS, Azure DevOps, Key Vault, Monitor) · AWS (EKS, ECS, Lambda, RDS, CloudWatch) ·
Terraform · Kubernetes · Helm · Argo CD · Docker · Prometheus · Grafana · GitHub Actions · Python · Bash · PowerShell

Open to Senior DevOps / SRE / Platform roles in Ahmedabad, Pune or Bengaluru.

[pavantrivedi.github.io](https://pavantrivedi.github.io) &nbsp;&nbsp;
[LinkedIn](https://www.linkedin.com/in/pavan-trivedi-85052818b/) &nbsp;&nbsp;
[pavantrivedi2001@gmail.com](mailto:pavantrivedi2001@gmail.com)
