# Project Phoenix | Ansible Infrastructure Automation

**Built from scratch: a multi-tier application infrastructure with load balancing, application-layer fault tolerance, and automated deployments.**

Phoenix is a hands-on DevOps project in which I configured four Ubuntu virtual machines and automated their management using Ansible. The project covers the infrastructure lifecycle, from initial server preparation and SSH access to security hardening, scaling, rolling updates, rollback, and troubleshooting.

## Architecture

```text
          Ansible Control Node (Ubuntu WSL)
               SSH management of all nodes

                         Client
                           |
                       HTTPS :443
                           |
                    Nginx Load Balancer
                      /           \
                 HTTP :80       HTTP :80
                    /               \
              App Server 1      App Server 2
                    \               /
                     \             /
                       PostgreSQL
                       TCP :5432
```

| Component | Responsibility |
| --- | --- |
| Control Node | Centralized Ansible orchestration |
| Load Balancer | HTTPS termination, reverse proxy, traffic distribution |
| Two Application Servers | Redundant web content delivery and rolling deployments |
| Database Server | PostgreSQL database and access configuration |

Static HTML releases simulate application deployments. Database connectivity is configured and tested separately. Application nodes provide redundancy; the load balancer and database are single points of failure.

## Technology Stack

| Area | Tools and technologies |
| --- | --- |
| Automation | Ansible, YAML, Jinja2, Ansible Galaxy |
| Platform | Ubuntu, Linux, VirtualBox, WSL |
| Services | Nginx, PostgreSQL, systemd, Chrony |
| Security | SSH, Ansible Vault, Fail2ban, OpenSSL, TLS |
| Validation | Ansible Lint, Check Mode, Diff Mode, Curl, Ansible Debugger |
| Version Control | Git, GitHub, GitLab |

## Implementation

### 01 — Infrastructure and connectivity

- Prepared Ubuntu virtual machines and an Ansible Control Node in WSL.
- Configured SSH key authentication, a dedicated `deployer` user, sudo access, and centralized logging.
- Organized the inventory into `appservers`, `balancers`, `dbservers`, and `production` groups.
- Verified connectivity using Ansible ad-hoc commands.

### 02 — Linux administration

- Automated user and group management, UID/GID configuration, SSH key distribution, file ownership, and permissions.
- Configured application accounts, shared log directories, and SetGID inheritance.
- Collected system facts and tested package management idempotency.

### 03 — Web and database services

- Automated Nginx and PostgreSQL installation, repository configuration, package management, and service startup.
- Managed Nginx configuration, systemd overrides, handlers, and web content.
- Configured PostgreSQL users, databases, privileges, network access, and client authentication (`pg_hba.conf`).
- Verified database readiness and connectivity.

### 04 — Variables and dynamic configuration

- Separated configuration from execution logic using `group_vars`, role variables, and defaults.
- Used facts, `groups`, `hostvars`, Jinja2 filters, loops, and conditions.
- Generated application database connection settings dynamically.
- Implemented OS-specific package installation logic; tested the infrastructure on Ubuntu.

### 05 — Load balancing and orchestration

- Generated Nginx upstream configuration dynamically from the application inventory and custom facts.
- Implemented persistent `active` and `drain` states for backend servers.
- Configured a fallback backend, configuration validation with `nginx -t`, backups, and graceful reloads.
- Enabled backend removal and reintegration without manually editing Nginx configuration.

### 06 — Reusable roles and security hardening

- Refactored the infrastructure into reusable Ansible roles coordinated by `site.yml`.
- Integrated the external `geerlingguy.security` role and Ansible Galaxy dependencies.
- Configured SSH hardening, Fail2ban, service accounts, and secure permissions.
- Automated time synchronization with Chrony and configured role dependencies.

### 07 — Secrets, HTTPS, and performance

- Protected sensitive variables and TLS key material using Ansible Vault.
- Configured HTTPS on the load balancer using a self-signed certificate and validated connectivity with Curl.
- Enabled SSH pipelining, multiplexing, persistent connections, and parallel execution.
- Used `profile_tasks` to identify time-consuming tasks and analyze execution performance.

### 08 — Scaling, rolling updates, and rollback

- Added a second application server and verified traffic distribution across both backends.
- Developed `deploy.yml` with `serial: 1`, task delegation, and pre-deployment availability checks.
- Implemented HTTP and content smoke tests, error detection, and automated rollback using `block` and `rescue`.
- Tested a successful release and an intentionally broken release. On failure, the affected node was restored to the predefined stable version and kept isolated while the remaining node continued serving traffic.

### 09 — Code quality and troubleshooting

- Fixed Ansible Lint violations, including FQCN usage, variable naming, permissions, role metadata, and change reporting.
- Previewed Nginx port changes using Check Mode and Diff Mode without applying them.
- Used the interactive Ansible Debugger to inspect and correct a failed task, then re-execute it without restarting the playbook.
- Resolved real issues involving SSH, inventory address changes, repository configuration, missing facts, and variable precedence.

## Rolling Deployment Workflow

```mermaid
flowchart TD
    A[Check available application servers] --> B[Drain one backend]
    B --> C[Update Nginx configuration]
    C --> D[Deploy new artifact]
    D --> E{Smoke tests pass?}
    E -->|Yes| F[Return backend to active state]
    F --> G[Reload Nginx and update next server]
    E -->|No| H[Restore stable artifact]
    H --> I[Verify rollback]
    I --> J[Keep backend isolated and stop deployment]
```

## Measured Results

| Metric | Result |
| --- | --- |
| Application servers | Scaled from 1 to 2 |
| Playbook execution before optimization | 4 min 38.789 sec |
| Playbook execution after optimization | 1 min 50.398 sec |
| Execution time reduction | 60.4% (approximately 2.53x faster) |
| Ansible Lint — `site.yml` | 0 failures, 0 warnings |
| Ansible Lint — `deploy.yml` | 0 failures, 0 warnings |
| HTTPS validation | Successful |
| Rolling deployment and rollback | Successfully tested |
| Interactive debugger recovery | Successfully tested |

Performance measurements were taken in the laboratory before adding the second application server. Lint results refer to the tested playbooks; the external Galaxy role was excluded from the `site.yml` lint run.

## Repository Structure

```text
ansible-phoenix/
├── ansible.cfg
├── hosts
├── site.yml
├── deploy.yml
├── debug_test.yml
├── requirements.yml
├── .gitignore
├── README.md
├── artifacts/
│   ├── v1.0.html
│   ├── v2.0.html
│   └── v_broken.html
├── group_vars/
└── roles/
    ├── phoenix_app/
    ├── phoenix_db/
    ├── phoenix_facts/
    ├── phoenix_nginx/
    ├── network_tools/
    └── timesync/
```

Main components shown; additional supporting files may be present.

## Getting Started

Prepare Ubuntu VMs, SSH access, a sudo-enabled automation user, Ansible dependencies, and local secrets. Adapt the inventory and local paths to your environment before deployment. Install the external roles and collections declared by the project.

```bash
# Verify connectivity
ansible production -m ping

# Validate syntax
ansible-playbook site.yml --syntax-check

# Deploy infrastructure
ansible-playbook site.yml

# Preview changes (ensure sensitive output is protected)
ansible-playbook site.yml --check --diff

# Deploy a new release
ansible-playbook deploy.yml -e "app_version=v2.0"

# Validate custom infrastructure code
ansible-lint --project-dir . --exclude roles/geerlingguy.security site.yml
ansible-lint --project-dir . deploy.yml
```

The repository is managed with Git and synchronized to GitHub and GitLab using SSH authentication. Vault passwords, unencrypted private keys, sensitive logs, and backups must remain outside version control.

## Limitations and Future Improvements

Phoenix is a completed laboratory project using production-oriented practices, not a fully highly available production system. Future improvements include redundant load balancers, PostgreSQL replication and failover, Terraform provisioning, CI/CD pipelines, centralized monitoring and logging, and automated backups.

**Status:** Completed DevOps portfolio project.
