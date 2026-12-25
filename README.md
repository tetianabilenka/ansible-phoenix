Project Phoenix — Automated and Fault-Tolerant Application Infrastructure with Ansible
Project Overview
Project Phoenix is an end-to-end DevOps infrastructure automation project built from scratch using Ansible.
The main goal was to design, deploy, configure, secure, and maintain a multi-tier application infrastructure with load balancing, horizontal scaling, automated deployments, and fault tolerance at the application layer.
Starting with clean Ubuntu virtual machines, I gradually transformed manually configured servers into a centralized, modular, and automated infrastructure managed through Infrastructure as Code (IaC).
The project covers the entire infrastructure lifecycle, from initial Linux server configuration and SSH access to security hardening, secrets management, performance optimization, rolling updates, automated rollback, and troubleshooting.
Infrastructure Architecture
The infrastructure consists of four Ubuntu virtual machines managed from an Ansible Control Node running in Ubuntu WSL.
                  Ansible Control Node
                      Ubuntu WSL
                           |
                    SSH / Ansible
                           |
             Manages all infrastructure nodes

                      Client
                         |
                     HTTPS :443
                         |
                Nginx Load Balancer
                   /            \
                  /              \
             HTTP :80         HTTP :80
                /                  \
         App Server 1          App Server 2
                \                  /
                 \                /
                   PostgreSQL 15
                      TCP :5432
Component
Purpose
Ansible Control Node
Centralized infrastructure management and orchestration
Nginx Load Balancer
HTTPS termination, reverse proxy, and traffic distribution
Application Server 1
Application content delivery
Application Server 2
Application redundancy and horizontal scaling
PostgreSQL Server
Centralized database infrastructure
The application layer is designed to continue serving requests when one application server is temporarily removed from the load balancer for maintenance or deployment.
Technology Stack
Category
Technologies
Infrastructure Automation
Ansible
Operating Systems
Linux, Ubuntu
Virtualization
Oracle VirtualBox, WSL
Configuration Languages
YAML, Jinja2, JSON
Scripting
Bash, Python-based Ansible modules
Web Infrastructure
Nginx, Reverse Proxy, Load Balancing
Database
PostgreSQL 15
Security
SSH, Ansible Vault, Fail2ban, UFW
Encryption
OpenSSL, SSL/TLS, AES-256
Service Management
Systemd, Chrony
Code Quality
Ansible Lint
Version Control
Git
Repository Management
GitHub, GitLab
Testing and Diagnostics
Curl, Ansible Debugger, Ansible Facts, Profile Tasks
Implementation
1. Infrastructure Preparation and Ansible Configuration
I prepared the initial virtual infrastructure using Oracle VirtualBox and configured Ubuntu WSL as the Ansible Control Node.
The initial infrastructure consisted of three virtual machines: an application server, a load balancer, and a database server. A second application server was added later to support horizontal scaling.
Implemented:
Installation and configuration of Ansible.
Preparation of Ubuntu virtual machines.
SSH key-based authentication.
Creation of a dedicated deployer automation user.
Configuration of passwordless sudo for infrastructure automation.
Centralized Ansible configuration through ansible.cfg.
Structured inventory with logical host groups.
Parent and child inventory groups.
Centralized Ansible execution logging.
Connectivity verification using the Ansible ping module.
The inventory separates servers according to their responsibilities:
appservers
balancers
dbservers
production
This allows individual infrastructure components or the entire environment to be managed from a single Control Node.
2. Linux Administration and Ad-Hoc Automation
I automated routine Linux administration tasks across multiple servers using Ansible Ad-Hoc commands.
Implemented:
Centralized user and group management.
Creation of the phoenix application service account.
Configuration of custom UID and GID values.
Creation of dedicated home directories.
Automated distribution of SSH public keys.
Configuration of file ownership and permissions.
Creation of shared application log directories.
SetGID permissions for group inheritance.
Execution of commands under different Linux users.
Controlled discovery and removal of outdated temporary files.
Collection of system information using Ansible Facts.
Verification of idempotent package management.
This stage established consistent Linux configuration across the managed infrastructure and reduced the need for repetitive manual administration.
3. Automated Nginx and PostgreSQL Deployment
I developed Ansible playbooks to automate the installation and configuration of the web and database infrastructure.
Nginx Configuration
Installation of Nginx from the official package repository.
Verification of repository GPG signing keys and fingerprints.
APT repository configuration and package prioritization.
Installation of a specific Nginx package version.
Package version locking to prevent unintended upgrades.
Configuration of systemd service overrides.
Increasing the open file descriptor limit.
Automated generation of web content.
Service startup and enablement after system reboot.
Configuration updates through Ansible handlers.
PostgreSQL Configuration
Installation of PostgreSQL 15 from the official PostgreSQL repository.
Repository signing key and fingerprint verification.
Installation of required Python database adapters.
Configuration of PostgreSQL network listening addresses.
Configuration of client authentication through pg_hba.conf.
Automated database and database user creation.
Database privilege management.
Service configuration and startup.
Database availability and connectivity checks.
The PostgreSQL infrastructure was prepared for application connectivity without requiring manual database configuration on the target server.
4. Data Abstraction and Dynamic Infrastructure Configuration
I refactored the initial playbooks to separate infrastructure configuration from execution logic.
Instead of hardcoding server addresses, package versions, service names, and configuration parameters directly in tasks, I introduced reusable variables and structured configuration files.
Implemented:
Global and group-specific variables.
Configuration management through group_vars.
Variable precedence.
Ansible Facts and Magic Variables.
Dynamic database server discovery.
Cross-host variable access using groups and hostvars.
Automated generation of application database connection files.
Jinja2 expressions and filters.
Loops and structured data.
Conditional task execution.
Operating system detection.
Application servers automatically obtain the database address from infrastructure facts and generate their database connection configuration.
I also automated the creation of dedicated system accounts representing application components:
phoenix-auth
phoenix-core
phoenix-worker
Conditional package installation was implemented for Debian-based and Red Hat-based operating systems using the appropriate package managers.
The complete infrastructure was deployed and tested on Ubuntu.
5. Dynamic Load Balancing and Infrastructure Orchestration
I implemented a dynamic Nginx configuration that automatically adapts to the current state of application servers.
Each application server maintains a custom Ansible fact stored in:
/etc/ansible/facts.d/phoenix.fact
The server can have one of two operational states:
State
Description
active
The server participates in load balancing
drain
The server is excluded from new traffic routing
The Nginx upstream configuration is generated dynamically using Jinja2 templates and the application server states.
Implemented:
Custom Ansible Facts.
Persistent server state management.
Dynamic upstream generation.
Automatic discovery of application servers.
Conditional inclusion of active backends.
Defensive configuration handling for missing facts.
A local fallback backend.
A maintenance fallback when no application servers are active.
Configuration validation before applying changes.
Automatic configuration backups.
Graceful Nginx reloads using handlers.
Before replacing the existing configuration, Ansible validates the generated Nginx configuration using nginx -t.
This prevents invalid configuration files from replacing the working configuration.
The implemented orchestration allows application servers to be removed from traffic routing without manually editing the Nginx configuration.
6. Modular Architecture, Reusable Roles, and Ansible Galaxy
As the project became more complex, I refactored the infrastructure into reusable Ansible roles.
The main site.yml playbook was transformed into a centralized orchestration manifest responsible for coordinating infrastructure components.
Custom Ansible Roles
Role
Responsibility
phoenix_nginx
Nginx installation, load balancing, HTTPS, templates, and handlers
phoenix_db
PostgreSQL installation, configuration, users, and databases
phoenix_app
Application configuration and system accounts
phoenix_facts
Application server state and custom facts management
network_tools
Conditional installation of network administration tools
timesync
Time synchronization using Chrony
Each role separates configuration logic into appropriate directories, including tasks, defaults, variables, handlers, templates, and metadata.
External Dependencies
I integrated external dependencies from Ansible Galaxy instead of implementing every infrastructure component manually.
The project uses:
geerlingguy.security
community.postgresql
community.general
ansible.posix
The requirements.yml file provides the basis for dependency installation and environment reproducibility.
I also configured a role dependency between PostgreSQL and the time synchronization role.
Infrastructure Security
Security configuration includes:
SSH hardening.
Disabling SSH root login.
Disabling SSH password authentication.
SSH public key authentication.
Disabling authentication with empty passwords.
Automated Fail2ban configuration.
SSH intrusion prevention.
UFW firewall configuration.
Controlled service port access.
Secure file ownership and permissions.
Dedicated service accounts.
Time synchronization using Chrony.
I verified SSH configuration, Fail2ban service availability, PostgreSQL readiness, time synchronization, and HTTP accessibility.
7. Secrets Management, HTTPS, and Performance Optimization
Ansible Vault
I implemented encrypted secrets management using Ansible Vault.
Sensitive information is separated from ordinary configuration variables and protected using AES-256 encryption.
Implemented:
Encryption of database credentials.
Encryption of individual variables.
Encryption of multiline secrets.
Secure storage of TLS private keys.
Non-interactive Vault decryption.
Local Vault password file configuration.
Git exclusions for sensitive files.
Protection against accidental exposure of secrets.
Vault passwords and unencrypted private keys are not stored in remote Git repositories.
HTTPS and TLS Configuration
I migrated the load balancer from HTTP to HTTPS.
Implemented:
Generation of a self-signed TLS certificate using OpenSSL.
RSA 2048-bit private key generation.
Subject Alternative Name configuration.
Encrypted storage of TLS material.
Automated certificate and private key deployment.
Restricted permissions for private keys.
HTTPS configuration on port 443.
Automated firewall configuration.
Certificate and private key validation.
Nginx configuration verification.
HTTPS connectivity testing.
HTTPS connectivity was successfully verified using Curl with certificate validation enabled.
TLS is terminated at the Nginx load balancer, while backend application traffic uses HTTP within the laboratory network.
Ansible Performance Optimization
I optimized Ansible execution to reduce SSH connection overhead and improve infrastructure configuration performance.
Implemented:
SSH Pipelining.
SSH Multiplexing.
ControlMaster.
ControlPersist.
Persistent SSH connections.
SSH connection reuse.
Parallel execution using forks.
APT cache optimization.
Ansible callback plugins.
Task-level performance profiling.
Analysis of SSH connection logs.
Performance Results
Metric
Before Optimization
After Optimization
Playbook execution time
4 min 38.789 sec
1 min 50.398 sec
Relative execution speed
1x
Approximately 2.53x
Execution time reduction
—
Approximately 60.4%
These results were measured in the laboratory environment before adding the second application server.
I also used the profile_tasks callback plugin to identify the most time-consuming tasks, including SSH security configuration, fact gathering, and package management.
A subsequent profiled execution completed in approximately 1 minute and 49 seconds.
8. Horizontal Scaling, Rolling Updates, and Automated Rollback
I extended the infrastructure by adding a second application server.
The new server was integrated into the existing infrastructure using Ansible without redesigning the main playbook.
Implemented:
Horizontal scaling (Scale Out).
Multi-server application infrastructure.
Dynamic backend discovery.
Automated integration of additional application servers.
Traffic distribution between application nodes.
Fault tolerance at the application layer.
Deployment Artifacts
I prepared three application artifacts to simulate application releases and deployment failures.
Artifact
Purpose
v1.0.html
Initial stable application version
v2.0.html
New application release
v_broken.html
Intentionally broken release for failure testing
The application releases use static HTML artifacts to demonstrate infrastructure orchestration and deployment strategies.
Rolling Deployment Strategy
I developed a dedicated deploy.yml playbook to perform sequential application updates using serial: 1.
The deployment workflow is:
Start Deployment
      |
Check Available Application Servers
      |
Select One Application Server
      |
Set Server Status to Drain
      |
Update Load Balancer Configuration
      |
Deploy New Application Version
      |
Run Smoke Tests
      |
      +-------------------------+
      |                         |
    Success                  Failure
      |                         |
Set Status to Active      Restore Stable Version
      |                         |
Reload Load Balancer      Verify Restored Version
      |                         |
Update Next Server        Keep Server Isolated
                                |
                         Stop Further Deployment
Implemented:
Sequential execution using serial.
Cross-host task delegation using delegate_to.
Delegated fact gathering.
Pre-deployment availability checks.
Automated server removal from traffic routing.
Application deployment.
HTTP status code verification.
Application content verification.
Automated smoke tests.
Failure detection using failed_when.
Error handling using block and rescue.
Automated rollback to a stable version.
Deployment interruption after a critical failure.
Reintroduction of successfully updated servers into load balancing.
Availability Testing
I tested traffic distribution across both application servers and performed rolling updates while monitoring HTTPS requests to the load balancer.
The intentionally broken release was used to verify the failure-handling mechanism.
After the failed deployment, the affected server remained isolated in the drain state, while the second application server continued serving traffic.
This demonstrates how automated deployment strategies can reduce service disruption and prevent a faulty release from being deployed across the entire application layer.
The rollback mechanism restores a predefined stable application artifact.
9. Code Quality, Validation, and Interactive Troubleshooting
I completed a dedicated code quality and troubleshooting stage to improve the maintainability and reliability of the infrastructure code.
Static Code Analysis
I installed and configured Ansible Lint and corrected identified issues throughout the custom infrastructure code.
Improvements included:
Fully Qualified Collection Names (FQCN).
YAML formatting and indentation.
Consistent task naming.
Role-specific variable naming.
Explicit file permissions.
Correct privilege escalation configuration.
Improved role metadata.
Accurate change reporting.
Removal of unnecessary code formatting violations.
The external Ansible Galaxy role was excluded from custom code quality validation.
Final lint results:
Playbook
Failures
Warnings
site.yml
0
0
deploy.yml
0
0
Both playbooks passed the Ansible Lint production profile.
Check Mode and Diff Mode
I used Ansible Check Mode and Diff Mode to preview infrastructure changes before applying them.
I tested a configuration change to the Nginx listening port and verified the proposed configuration differences without applying the changes to the running service.
This approach helps identify unexpected configuration changes before deployment.
Interactive Ansible Debugger
I created a dedicated troubleshooting playbook named debug_test.yml.
An intentionally incorrect file path was used to simulate a deployment failure.
Using the interactive Ansible Debugger, I:
Inspected failed task arguments.
Examined Ansible variables.
Identified the incorrect source file.
Modified task parameters during execution.
Re-executed the failed task.
Continued the playbook without restarting the entire execution.
The playbook completed successfully after the interactive correction.
Practical Troubleshooting
Throughout the project, I identified and resolved real infrastructure and automation issues, including:
SSH connectivity and authentication problems.
Firewall-related connectivity failures.
Invalid Nginx upstream configurations.
PostgreSQL repository configuration errors.
Missing Ansible variables and host facts.
Variable precedence conflicts.
Ansible Vault decryption issues.
Changing virtual machine IP addresses.
YAML syntax and formatting problems.
Failed deployment tasks.
Project Structure
ansible-phoenix/
├── ansible.cfg
├── hosts
├── site.yml
├── deploy.yml
├── debug_test.yml
├── requirements.yml
├── README.md
├── .gitignore
│
├── artifacts/
│   ├── v1.0.html
│   ├── v2.0.html
│   └── v_broken.html
│
├── group_vars/
│   ├── all.yml
│   ├── appservers.yml
│   ├── balancers.yml
│   └── dbservers/
│       ├── vars.yml
│       └── vault.yml
│
└── roles/
   ├── phoenix_app/
   ├── phoenix_db/
   ├── phoenix_facts/
   ├── phoenix_nginx/
   ├── network_tools/
   └── timesync/
The diagram represents the main project components. Additional supporting playbooks and configuration files may also be present.
Getting Started
Prerequisites
Ubuntu virtual machines.
Ansible Control Node.
Ansible and Python.
SSH connectivity to managed servers.
A configured automation user with sudo access.
Git.
Required Ansible roles and collections.
Before running the project in another environment, update the inventory, local filesystem paths, SSH configuration, network settings, and encrypted secrets.
Virtual machines and initial SSH access must be prepared before executing the infrastructure playbooks.
Install Dependencies
ansible-galaxy role install -r requirements.yml -p ./roles
ansible-galaxy collection install -r requirements.yml
ansible-galaxy collection install ansible.posix
Verify Infrastructure Connectivity
ansible production -m ping
Validate Playbook Syntax
ansible-playbook site.yml --syntax-check
Inspect Target Hosts and Tasks
ansible-playbook site.yml --list-hosts
ansible-playbook site.yml --list-tasks
Deploy Infrastructure
ansible-playbook site.yml
Preview Configuration Changes
ansible-playbook site.yml --check --diff
Check Mode should be used with an understanding of module limitations. Sensitive tasks must have appropriate output protection before Diff Mode is enabled.
Perform a Rolling Update
ansible-playbook deploy.yml -e "app_version=v2.0"
Test Automated Rollback
ansible-playbook deploy.yml -e "app_version=v_broken"
The broken release is intended exclusively for controlled laboratory testing.
Validate Code Quality
ansible-lint --project-dir . \
 --exclude roles/geerlingguy.security site.yml
ansible-lint --project-dir . deploy.yml
Measure Execution Performance
time ansible-playbook site.yml
Test Interactive Debugging
ansible-playbook debug_test.yml
The interactive debugger is triggered when the test playbook contains an intentionally invalid source file path.
Version Control and Repository Management
The project is managed using Git and maintained in both GitHub and GitLab repositories.
Implemented:
Local Git repository initialization.
Main branch management.
Git staging and commits.
SSH-based authentication.
Multiple remote repositories.
Project version history.
Repository synchronization.
Technical documentation.
Sensitive file exclusion using .gitignore.
The same local Git repository is used to maintain both remote repositories.
Security Considerations
The following files must not be committed to version control:
Vault password files.
Unencrypted database credentials.
Private SSH keys.
Unencrypted TLS private keys.
Sensitive infrastructure logs.
Backup files containing secrets.
Local environment files.
Encrypted Ansible Vault files may be maintained in the repository. Their decryption password must be distributed separately through a secure mechanism.
The infrastructure uses a self-signed TLS certificate suitable for a laboratory environment.
Project Results
As a result of this project, I built a centralized and automated infrastructure management solution capable of:
Deploying and configuring Linux application infrastructure from scratch.
Managing multiple servers from a single Ansible Control Node.
Automating Nginx and PostgreSQL configuration.
Maintaining consistent infrastructure configuration.
Dynamically discovering infrastructure components.
Managing application server states.
Distributing traffic across multiple application servers.
Supporting horizontal scaling.
Protecting sensitive infrastructure configuration.
Automating infrastructure security configuration.
Performing sequential application deployments.
Detecting unsuccessful application releases.
Automatically restoring a stable application version.
Isolating failed application servers.
Reducing deployment execution time.
Validating infrastructure code.
Troubleshooting failed tasks interactively.
Current Limitations and Future Improvements
Project Phoenix is a completed hands-on DevOps laboratory project based on production-oriented infrastructure automation practices.
The application layer provides redundancy through multiple application servers. However, the load balancer and PostgreSQL database remain single points of failure.
Potential future improvements include:
Highly available load balancers using Keepalived.
PostgreSQL replication and automatic database failover.
CI/CD integration using GitHub Actions or GitLab CI.
Automated infrastructure provisioning using Terraform.
Centralized monitoring using Prometheus and Grafana.
Centralized logging and alerting.
Automated certificate renewal.
Backup and disaster recovery automation.
Infrastructure testing using Molecule.
Containerized application deployments.
Dependency version pinning.
Skills Demonstrated
Infrastructure as Code · Configuration Management · Linux Administration · Infrastructure Automation · Ansible · YAML · Jinja2 · Bash · SSH · Nginx · PostgreSQL · Load Balancing · Horizontal Scaling · Application-Layer Fault Tolerance · Security Hardening · Secrets Management · SSL/TLS · Rolling Deployments · Automated Rollback · Performance Optimization · Infrastructure Orchestration · Git · GitHub · GitLab · Troubleshooting
Project Status
Completed — DevOps Infrastructure Automation Portfolio Project
Project Phoenix demonstrates the practical implementation of automated, secure, scalable, and maintainable application infrastructure, from initial server preparation to deployment orchestration and failure recovery.
Built from scratch as a hands-on DevOps engineering project.
