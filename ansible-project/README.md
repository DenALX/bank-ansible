# Ansible Infrastructure Automation Project

Production-ready Ansible project for automating OS hardening and enterprise software deployment.

## 📁 Project Structure

```
ansible-project/
├── ansible.cfg                 # Ansible configuration
├── requirements.yml            # Galaxy dependencies
├── inventory/
│   └── hosts                   # Inventory file
├── group_vars/
│   ├── all.yml                 # Global variables
│   └── middleware-server.yml   # Middleware-specific vars
├── host_vars/                  # Host-specific variables
├── vault/
│   └── secrets.yml             # Encrypted secrets (ansible-vault)
├── playbooks/
│   └── site.yml                # Main playbook
└── roles/
    ├── os-hardening/           # OS hardening role
    ├── nfs-software-distribute/# NFS distribution role
    ├── activemq/               # ActiveMQ deployment
    ├── keycloak/               # Keycloak deployment
    ├── nexus/                  # Nexus Repository deployment
    └── haproxy/                # HAProxy deployment
```

## 🚀 Quick Start

### 1. Install Dependencies

```bash
# Install Ansible collections and roles
ansible-galaxy install -r requirements.yml
```

### 2. Setup Ansible Vault

```bash
# Create vault password file
echo "your_vault_password" > ~/.ansible/vault_pass.txt
chmod 600 ~/.ansible/vault_pass.txt

# Encrypt secrets file
ansible-vault encrypt vault/secrets.yml

# Or create new encrypted file
ansible-vault create vault/secrets.yml
```

### 3. Configure Inventory

Edit `inventory/hosts` with your actual server IPs:

```ini
[app-servers]
app-server-01 ansible_host=192.168.1.10
...

[middleware-server]
middleware-server-01 ansible_host=192.168.1.40
```

### 4. Run Playbook

```bash
# Dry-run (check mode)
ansible-playbook playbooks/site.yml --check --diff

# Full run with vault
ansible-playbook playbooks/site.yml --vault-password-file=~/.ansible/vault_pass.txt

# Run specific tags
ansible-playbook playbooks/site.yml --tags "os,activemq"

# Limit to specific hosts
ansible-playbook playbooks/site.yml --limit middleware-server
```

## 🔐 Vault Commands

```bash
# View encrypted file
ansible-vault view vault/secrets.yml

# Edit encrypted file
ansible-vault edit vault/secrets.yml

# Re-key (change password)
ansible-vault rekey vault/secrets.yml

# Decrypt file
ansible-vault decrypt vault/secrets.yml
```

## 🏷️ Available Tags

| Tag | Description |
|-----|-------------|
| `os` | OS hardening and base packages |
| `hardening` | Security hardening tasks |
| `nfs` | NFS server/client configuration |
| `activemq` | ActiveMQ deployment |
| `keycloak` | Keycloak deployment |
| `nexus` | Nexus Repository deployment |
| `haproxy` | HAProxy load balancer |
| `validate` | Post-deployment validation |

## 🧪 Testing

```bash
# Syntax check
ansible-playbook playbooks/site.yml --syntax-check

# Lint with ansible-lint
ansible-lint playbooks/site.yml

# Lint YAML files
yamllint roles/*/tasks/*.yml

# Test with molecule (per role)
cd roles/os-hardening && molecule test
```

## 📊 Service Ports

| Service | Port | Protocol |
|---------|------|----------|
| ActiveMQ Console | 8161 | HTTP |
| ActiveMQ OpenWire | 61616 | TCP |
| Keycloak | 8080 | HTTP |
| Nexus | 8081 | HTTP |
| HAProxy Stats | 8404 | HTTP |

## 🔧 Configuration Variables

Key variables in `group_vars/middleware-server.yml`:

```yaml
# ActiveMQ
activemq_jvm_xms: 512m
activemq_jvm_xmx: 1024m
activemq_console_port: 8161

# Keycloak
keycloak_jvm_xms: 1024m
keycloak_jvm_xmx: 2048m
keycloak_http_port: 8080

# Nexus
nexus_jvm_xms: 1200m
nexus_jvm_xmx: 1200m
nexus_http_port: 8081
```

## 🛡️ Security Features

- All passwords stored in ansible-vault
- SSH hardening (key-only auth, no root login)
- Systemd service hardening (NoNewPrivileges, ProtectSystem)
- Resource limits (ulimits) configured
- Minimal package installation

## 📝 CI/CD Integration

```yaml
# Example GitLab CI
stages:
  - lint
  - validate
  - deploy

lint:
  script:
    - ansible-lint playbooks/site.yml
    - yamllint .

validate:
  script:
    - ansible-playbook playbooks/site.yml --syntax-check
    - ansible-playbook playbooks/site.yml --check

deploy:
  script:
    - ansible-playbook playbooks/site.yml --vault-password-file=$VAULT_PASS
  when: $CI_COMMIT_BRANCH == "main"
```

## 📄 License

Internal use only - Company Confidential
