### Pavan Trivedi

Platform and DevOps engineer in Gujarat, India, currently at Infynno Solutions. I build the infrastructure
that lets teams ship to AWS and Azure without surprises, and lately, infrastructure for serving LLMs.

Each project below is tested by CI on every push, and each README says what it does not do yet.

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

[pavantrivedi.github.io](https://pavantrivedi.github.io) &nbsp;&nbsp; [pavantrivedi2001@gmail.com](mailto:pavantrivedi2001@gmail.com)
