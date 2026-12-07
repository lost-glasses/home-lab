# Ansible Automation – Home Lab

## 1. Overview

This project demonstrates the use of Ansible for configuration management and automation across a small Kubernetes home lab.

The Ansible Controller runs on the Kubernetes control-plane node and manages the lab servers through SSH.

The project focuses on:
- Inventory management
- SSH-based remote connectivity
- System auditing
- Group and host variables
- Variable precedence
- Jinja2 templating
- Automated configuration file generation
- Troubleshooting and debugging

## 2. Lab Architecture

| Host | Role | Example IP |
|---|---|---|
| lab-controller | Ansible Controller / Kubernetes Control Plane | 192.0.2.10 |
| lab-worker | Kubernetes Worker | 192.0.2.11 |

> The addresses above are documentation examples, not the actual lab addresses.

### Ansible Environment

| Component | Version / Technology |
|---|---|
| Operating System | Ubuntu Server 22.04 LTS |
| Ansible Core | 2.17.14 |
| Python | 3.10 |
| Connection | SSH |
| Configuration Format | YAML |
| Template Engine | Jinja2 |

## 3. Project Structure

```text
ansible/
├── inventory/
│   ├── group_vars/
│   │   ├── all.yml
│   │   └── kubernetes.yml
│   ├── host_vars/
│   │   └── server3.yml
│   └── hosts.ini
│
├── playbooks/
│   ├── audit.yml
│   ├── vars-check.yml
│   ├── host-vars-check.yml
│   └── template-demo.yml
│
└── templates/
    └── server-info.conf.j2
```

## 4. Inventory Management

The inventory defines managed hosts and organizes them into groups.

Example:

```ini
[control_plane]
lab-controller ansible_host=192.0.2.10 ansible_user=admin

[workers]
lab-worker ansible_host=192.0.2.11 ansible_user=admin

[kubernetes:children]
control_plane
workers
```

The `kubernetes` parent group includes both the control-plane and worker groups.

### Inventory Verification

```bash
ansible-inventory -i inventory/hosts.ini --graph
```

## 5. SSH Connectivity

SSH key-based authentication was configured between the Ansible Controller and managed nodes.

This allows Ansible to execute remote tasks without repeatedly requesting SSH passwords.

### Connectivity Test

```bash
ansible all -i inventory/hosts.ini -m ansible.builtin.ping
```

Successful connectivity returns:

```text
SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

## 6. Variable Management

Ansible variables were organized using `group_vars` and `host_vars`.

### Global Variables

File: `inventory/group_vars/all.yml`

```yaml
---
ansible_python_interpreter: /usr/bin/python3
```

This defines the Python interpreter used by Ansible on managed hosts.

### Group Variables

File: `inventory/group_vars/kubernetes.yml`

```yaml
---
cluster_name: development
kubernetes_version: "1.37.2"
container_runtime: containerd
cni_plugin: flannel
deployment_environment: production
```

These variables apply to all hosts in the `kubernetes` inventory group.

### Host Variables

File: `inventory/host_vars/server3.yml`

```yaml
---
deployment_environment: testing
```

This defines a host-specific value for `server3`.

### Variable Verification

```bash
ansible-inventory -i inventory/hosts.ini --host lab-controller
```

## 7. Variable Precedence

A practical example was implemented to demonstrate how host-specific variables override group-level variables.

| Host | Variable | Effective Value |
|---|---|---|
| lab-controller | deployment_environment | production |
| lab-worker | deployment_environment | testing |

The `deployment_environment` variable was defined at the Kubernetes group level and overridden for the worker using `host_vars`.

This demonstrates host-specific variable precedence over group variables.

## 8. System Auditing

A Playbook named `audit.yml` was created to collect basic system information.

The audit includes:
- Hostname
- Operating system and version
- Kernel version
- Root filesystem usage

Execution:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/audit.yml
```

## 9. Jinja2 Templates

Jinja2 was introduced to generate configuration files dynamically using inventory data and Ansible variables.

### Template File

Path: `templates/server-info.conf.j2`

```jinja2
HOSTNAME={{ inventory_hostname }}
IP_ADDRESS={{ ansible_host }}
ENVIRONMENT={{ deployment_environment }}
```

The template contains placeholders instead of hardcoded server-specific values.

### Template Deployment

The `template-demo.yml` Playbook uses the `ansible.builtin.template` module.

```yaml
---
- name: Generate Server Information Files
  hosts: kubernetes
  gather_facts: false

  tasks:
    - name: Generate server info file
      ansible.builtin.template:
        src: ../templates/server-info.conf.j2
        dest: /tmp/server-info.conf
```

Ansible renders the template separately for each managed host and creates the resulting file at `/tmp/server-info.conf`.

### Generated Configuration

Example output for the controller:

```ini
HOSTNAME=lab-controller
IP_ADDRESS=192.0.2.10
ENVIRONMENT=production
```

Example output for the worker:

```ini
HOSTNAME=lab-worker
IP_ADDRESS=192.0.2.11
ENVIRONMENT=testing
```

### Inspect Generated Files

```bash
ansible kubernetes -i inventory/hosts.ini \
  -m ansible.builtin.command \
  -a "cat /tmp/server-info.conf"
```

## 10. Troubleshooting and Lessons Learned

### Issue 1 – YAML Indentation

**Problem:**

The initial Playbook had incorrect indentation. The `tasks` section was placed outside the Play definition.

Ansible returned:

```text
'ansible.builtin.template' is not a valid attribute for a Play
```

**Solution:**

Corrected the YAML hierarchy so that `tasks` was nested under the Play and the template module was nested under its task.

**Lesson learned:**

YAML indentation defines the structure and hierarchy of Ansible Playbooks.

### Issue 2 – Template File Not Found

**Problem:**

The template module could not locate `server-info.conf.j2`.

Ansible searched relative to the Playbook directory, while the actual template was stored in the project's separate `templates` directory.

**Solution:**

Updated the source path:

```yaml
src: ../templates/server-info.conf.j2
```

**Lesson learned:**

Template source paths must correctly identify files on the Ansible Controller. The template is not initially expected to exist on the remote host.

### Issue 3 – Reserved Variable Name

**Problem:**

The variable name `environment` produced a reserved-name warning and did not provide the intended custom value.

**Solution:**

Replaced it with a more specific variable name:

```yaml
deployment_environment: production
```

The worker then received its own override:

```yaml
deployment_environment: testing
```

**Lesson learned:**

Use descriptive variable names and avoid Ansible reserved names.

### Issue 4 – Understanding Syntax Checks

**Problem:**

The Playbook passed `--syntax-check`, but execution still failed because the template file could not be found.

**Solution:**

Verified the template's actual location and corrected its source path.

**Lesson learned:**

A syntax check validates Playbook structure. It does not guarantee that every external file required during execution exists.

## 11. Useful Commands

| Purpose | Command |
|---|---|
| Check Ansible version | `ansible --version` |
| Display inventory graph | `ansible-inventory -i inventory/hosts.ini --graph` |
| Test connectivity | `ansible all -i inventory/hosts.ini -m ansible.builtin.ping` |
| Inspect host variables | `ansible-inventory -i inventory/hosts.ini --host lab-controller` |
| Run system audit | `ansible-playbook -i inventory/hosts.ini playbooks/audit.yml` |
| Validate Playbook syntax | `ansible-playbook -i inventory/hosts.ini playbooks/template-demo.yml --syntax-check` |
| Generate configuration files | `ansible-playbook -i inventory/hosts.ini playbooks/template-demo.yml` |

## 12. Security Considerations

Before publishing this project:

- Replace private IP addresses with documentation examples.
- Do not publish private SSH keys.
- Do not commit passwords, tokens, or credentials.
- Keep the real inventory file out of public version control.
- Publish a sanitized inventory example instead.

## 13. Current Progress

Implemented:
- Ansible installation and initial configuration
- Inventory and host grouping
- SSH key-based connectivity
- Global, group, and host variables
- Variable precedence demonstration
- System auditing
- Jinja2 template creation
- Dynamic configuration file generation
- Troubleshooting and debugging

Further development:
- User management
- Package management
- Service management
- Handlers
- Ansible Roles
- Ansible Vault
- More advanced automation workflows
