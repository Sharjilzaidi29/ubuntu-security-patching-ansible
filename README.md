# Safe & Idempotent Ubuntu 24.04 Security Patching with Ansible

An inventory-driven Ansible playbook that safely applies Ubuntu 24.04 (noble) security updates and urgent hotfixes with pre-checks, conditional reboots, rolling batches, post-patch verification, and timestamped audit reports.

## Prerequisites
- *Controller:* Ansible (ansible-core >= 2.15), ansible-lint, yamllint
- *Target Nodes:* Ubuntu 24.04 LTS (noble) VM with SSH access and sudo privileges
- *Collections:* Installed via requirements.yml

```bash
ansible-galaxy collection install -r requirements.yml
```
## Test Evidence

### 1. Hotfix Run (hotfix_packages)
![Hotfix Run Output](screenshots/hotfix-run.png.png)

### 2. Ansible Lint Output
![Ansible Lint Output](screenshots/ansible-lint.png.png)

### 3. Before & After Patch Report
![Patch Report Before and After](screenshots/patch-report.png.png)
