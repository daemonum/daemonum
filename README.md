# Infrastructure Engineering | Platform Engineering | Automation

I build and operate infrastructure with an emphasis on automation, reliability, and reproducibility.

My work focuses on infrastructure as code, Kubernetes platform engineering, configuration management, and GitOps. I maintain and develop self-hosted infrastructure environments to explore distributed systems, automate infrastructure lifecycle management, and implement production-oriented operational practices.

My projects emphasize declarative configuration, automated provisioning, controlled deployments, secure secrets management, and infrastructure that can be consistently rebuilt and maintained.

> **About these repositories:** all of this work began in my private GitLab, where it ran on GitLab CI/CD. I've since migrated it to GitHub and rebuilt the pipelines on GitHub Actions, so the public commit history is shorter than the projects themselves. Earlier versions of the platform ran on RKE2, Longhorn, HashiCorp Vault and Argo CD for a while before I moved to Talos Linux, LINSTOR/DRBD, Infisical and Flux.
 
## Technical Focus

| Area | Technologies |
|---|---|
| Infrastructure as Code | Terraform, OpenTofu |
| Configuration Management | Ansible, Packer |
| Container Orchestration | Kubernetes, RKE2, Talos Linux, Docker |
| GitOps | Flux CD, Argo CD, Helm, Kustomize |
| CI/CD | GitLab CI/CD, GitHub Actions |
| Networking | Cilium, MetalLB, Envoy Gateway, DNS |
| Storage | Longhorn, LINSTOR, DRBD |
| Security | HashiCorp Vault, SOPS, Infisical, Kyverno |
| Observability | Prometheus, Grafana, Loki, Alertmanager |
| Application Integration | Python, Model Context Protocol (MCP), REST APIs |
| Virtualization | Azure, Proxmox, Linux |

## Featured Projects

### [platform-gitops](https://github.com/daemonum/platform-gitops)

Kubernetes platform configuration managed through GitOps.

Explores cluster lifecycle management, declarative infrastructure, networking, distributed storage, security policies, secrets management, and automated platform bootstrap using Talos Linux and Flux CD.

### [terraform-proxmox](https://github.com/daemonum/terraform-proxmox)

Infrastructure provisioning and lifecycle automation using Terraform/OpenTofu.

Focuses on reusable infrastructure modules, remote state management, encrypted secrets, CI/CD validation, deployment approvals, and infrastructure drift detection.

### [terraform-azure](https://github.com/daemonum/terraform-azure)

A production-style Azure Kubernetes Service platform built entirely in Terraform, designed for a regulated healthcare environment and deployed through an approval-gated GitHub Actions pipeline.

Focuses on reusable modules, OIDC sign-in with no stored credentials, private networking, least-privilege access, encrypted approval-gated plans, policy scanning, and post-deployment verification with PowerShell. Deployed, verified and torn down end to end through the pipeline.

### [packer-proxmox](https://github.com/daemonum/packer-proxmox)

Automated virtual machine image creation using Packer and Proxmox.

Builds reusable Linux templates with automated installation, provisioning, and configuration management.

### [foundry-vtt-mcp](https://github.com/daemonum/foundry-vtt-mcp)

A Python-based Model Context Protocol (MCP) server that connects AI assistants to Foundry Virtual Tabletop through a private REST API relay.

Implements typed MCP tools for interacting with campaign data, including actors, items, scenes, journals, encounters, and compendiums. Features authenticated communication, validated write operations, read-back verification, PostgreSQL-backed workflow checkpoints, and Kubernetes deployment.

### [platform-dotfiles](https://github.com/daemonum/platform-dotfiles)

Reproducible development environment configuration and automation.

Uses GNU Stow and shell tooling to manage workstation configuration and development workflows.

## Engineering Principles

- **Infrastructure as Code:** Provision and manage infrastructure declaratively.
- **GitOps:** Use Git as the source of truth for infrastructure and application configuration.
- **Automation:** Minimize repetitive manual operations through reproducible workflows.
- **Security:** Apply least-privilege access, encrypted secrets, and policy-based controls.
- **Reliability:** Design for failure, recovery, observability, and maintainability.
- **Reproducibility:** Build environments that can be consistently provisioned and rebuilt.

## Certifications

- Microsoft Certified: Azure Administrator Associate (AZ-104)
- Certified Kubernetes Administrator (CKA)

---

[LinkedIn](https://linkedin.com/in/mlocki)
