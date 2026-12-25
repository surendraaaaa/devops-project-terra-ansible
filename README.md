# devops-project-terra-ansible

Terraform + Ansible: an end-to-end reference for automated cloud infrastructure provisioning and configuration, with Kubernetes manifests and CI/CD pipelines for a frontend/backend application.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Why this exists

Most tutorials cover Terraform, Ansible, and Kubernetes separately. This project connects them in one working example so you can see how infrastructure provisioning, configuration management, and application deployment fit together.

## Repository layout

| Path | Purpose |
| --- | --- |
| `terraform/` | Infrastructure as code: `modules/`, `environment/`, plus `providers.tf`, `variables.tf`, `outputs.tf`, `terraform.tf`. |
| `ansible/` | Configuration management: `playbooks/`, `roles/`, `inventories/`, `group_vars/`, `k8s/`, `ansible.cfg`. |
| `k8s/` | Kubernetes manifests for the application. |
| `ci-cd/` | CI/CD pipeline definitions. |
| `frontend/`, `backend/`, `app/` | Sample application components. |
| `.github/` | GitHub configuration and workflows. |

## Workflow

1. **Provision** infrastructure with Terraform (`terraform init`, `plan`, `apply` from the chosen environment).
2. **Configure** the provisioned hosts with Ansible playbooks and roles.
3. **Deploy** the application to Kubernetes using the manifests.
4. **Automate** the steps above through the CI/CD pipelines.

## Getting started

```bash
git clone https://github.com/surendraaaaa/devops-project-terra-ansible.git
cd devops-project-terra-ansible/terraform
terraform init
terraform plan
```

Then run the Ansible playbooks against the generated inventory:

```bash
cd ../ansible
ansible-playbook -i inventories/<env> playbooks/<playbook>.yml
```

Review variables in `terraform/variables.tf` and `ansible/group_vars/` before applying anything to a real account.

## Prerequisites

- Terraform and Ansible installed locally.
- Credentials for your target cloud account, supplied through environment variables or a secrets manager, never committed to the repo.
- `kubectl` access to a cluster for the Kubernetes step.

## Contributing

Issues and pull requests are welcome, especially for documentation, security hardening, and additional environments.

## License

Released under the [MIT License](LICENSE).
