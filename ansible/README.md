# Ansible Automation – Home Lab

A practical Ansible project for automating, auditing, and managing a small Kubernetes home lab.

This project is part of the [Home Lab – Development Kubernetes Cluster](https://github.com/lost-glasses/home-lab) repository.

The main goal is to learn Ansible through real infrastructure tasks, starting with inventory management and configuration variables, then moving toward reusable automation with playbooks and Jinja2 templates.

---

## 1. Lab Infrastructure

The Ansible project manages the following Kubernetes nodes:

| Hostname | Role | IP Address | Operating System |
|---|---|---|---|
| mini | Control Plane / Ansible Controller | 192.168.157.128 | Ubuntu 22.04 |
| server3 | Worker Node | 192.168.157.129 | Ubuntu 22.04 |

Ansible is installed on `mini`, which acts as the Ansible control node.

The managed hosts are organized into inventory groups so that tasks can target individual machines or the entire Kubernetes environment.

## 2. Project Structure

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

### Directory Overview

| Directory / File | Purpose |
|---|---|
| `inventory/` | Defines managed hosts and groups |
| `group_vars/` | Variables shared by inventory groups |
| `host_vars/` | Variables specific to individual hosts |
| `playbooks/` | Contains automation tasks |
| `templates/` | Stores Jinja2 templates |
| `hosts.ini` | Defines the lab inventory |

## 3. Inventory Configuration

The inventory defines which machines Ansible manages and how they are grouped.

Current inventory:

```ini
[control_plane]
mini ansible_host=192.168.157.128 ansible_user=mini

[workers]
server3 ansible_host=192.168.157.129 ansible_user=server3

[kubernetes:children]
control_plane
workers
```

### Understanding the Groups

- `control_plane`: Contains the Kubernetes control plane.
- `workers`: Contains Kubernetes worker nodes.
- `kubernetes`: Parent group containing both groups.

Using a parent group allows us to execute a playbook against all Kubernetes nodes without listing each machine separately.

Example:

```bash
ansible kubernetes -i inventory/hosts.ini --list-hosts
```

## 4. Variables and Variable Precedence

Ansible variables allow us to separate configuration data from automation tasks.

Instead of repeating configuration values in every playbook, we define them in dedicated variable files.

### Global Variables

File: `inventory/group_vars/all.yml`

```yaml
---
ansible_python_interpreter: /usr/bin/python3
```

This variable applies to all hosts in the inventory.

### Kubernetes Group Variables

File: `inventory/group_vars/kubernetes.yml`

```yaml
---
cluster_name: development
kubernetes_version: "1.37.2"
container_runtime: containerd
cni_plugin: flannel
deployment_environment: production
```

These variables apply to all hosts belonging to the `kubernetes` group.

At this stage, these Kubernetes settings are configuration metadata used by our variable-checking playbook. They do not independently install or configure Kubernetes components.

### Host-Specific Variables

File: `inventory/host_vars/server3.yml`

```yaml
---
deployment_environment: testing
```

This variable overrides the group-level value for `server3`.

### Variable Precedence in Practice

The same variable can have different values depending on the host.

| Host | Group Value | Host-Specific Value | Effective Value |
|---|---|---|---|
| mini | production | Not defined | production |
| server3 | production | testing | testing |

This demonstrates how host-specific variables override group variables.

### Important Lesson

Ansible has a variable precedence system.

A variable defined at a more specific level can override a value inherited from a broader scope.

This makes it possible to maintain shared configuration while still supporting individual host requirements.

## 5. Playbooks

### 5.1 Server Audit

File: `playbooks/audit.yml`

The audit playbook collects basic information about the managed servers.

It uses Ansible facts to retrieve:

- Hostname
- Operating system
- Operating system version
- Kernel version

It also executes:

```bash
df -h /
```

The command checks filesystem usage on the root filesystem.

The output is registered in a variable and displayed using the debug module.

Run:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/audit.yml
```

Result:

The playbook successfully completed against both hosts.

```text
ok=6
changed=0
failed=0
```

The audit tasks are read-only and do not intentionally modify the managed systems.

### 5.2 Kubernetes Variables Check

File: `playbooks/vars-check.yml`

This playbook displays the Kubernetes configuration variables defined in the inventory.

It checks:

- Cluster name
- Kubernetes version
- Container runtime
- CNI plugin

Run:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/vars-check.yml
```

This helped verify that group variables were correctly loaded by Ansible.

### 5.3 Host Variables Check

File: `playbooks/host-vars-check.yml`

This playbook demonstrates host-specific variable overrides.

```yaml
---
- name: Check Host Variables
  hosts: kubernetes
  gather_facts: false

  tasks:
    - name: Display deployment environment
      ansible.builtin.debug:
        msg: "Host {{ inventory_hostname }} is in {{ deployment_environment }} environment"
```

Expected output:

```text
Host mini is in production environment
Host server3 is in testing environment
```

This confirms that `server3` uses its host-specific value instead of the inherited group value.

## 6. Jinja2 Templates

Jinja2 is a templating engine used by Ansible to generate configuration files dynamically.

Instead of manually creating a different configuration file for every server, we maintain one reusable template.

Ansible fills in the template using variables and host information.

### Template File

Location: `templates/server-info.conf.j2`

```jinja2
HOSTNAME={{ inventory_hostname }}
IP_ADDRESS={{ ansible_host }}
ENVIRONMENT={{ deployment_environment }}
```

### Template Playbook

Location: `playbooks/template-demo.yml`

```yaml
---
- name: generate server info files
  hosts: kubernetes
  gather_facts: false

  tasks:
    - name: generate server info file
      ansible.builtin.template:
        src: ../templates/server-info.conf.j2
        dest: /tmp/server-info.conf
```

Run:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/template-demo.yml
```

Ansible renders the template separately for each managed host.

### Generated Configuration

On `mini`:

```text
HOSTNAME=mini
IP_ADDRESS=192.168.157.128
ENVIRONMENT=production
```

On `server3`:

```text
HOSTNAME=server3
IP_ADDRESS=192.168.157.129
ENVIRONMENT=testing
```

Both files are generated at:

```text
/tmp/server-info.conf
```

### Why Templates Matter

Jinja2 templates are useful when the same configuration structure must be deployed to multiple servers with different values.

Common use cases include:

- Application configuration
- Nginx configuration
- Service configuration
- Environment-specific settings
- Dynamically generated configuration files

The same template can be reused across multiple machines without manually maintaining separate files.

## 7. Troubleshooting and Lessons Learned

During development, several issues helped us understand how Ansible processes playbooks, variables, and templates.

### Issue 1: Incorrect YAML Indentation

**Problem:**

The template module was initially placed at the wrong YAML indentation level.

Ansible returned an error similar to:

```text
'ansible.builtin.template' is not a valid attribute for a Play
```

**Cause:**

The module was not nested under a task.

**Solution:**

The correct structure is:

```yaml
- name: Example play
  hosts: kubernetes

  tasks:
    - name: Example task
      ansible.builtin.debug:
        msg: "Hello"
```

**Lesson:**

YAML indentation defines the structure of an Ansible playbook. A task module must be nested under `tasks`.

### Issue 2: Template File Not Found

**Problem:**

Ansible could not locate the template when the source was specified as:

```yaml
src: server-info.conf.j2
```

**Cause:**

The template was stored in the project's `templates/` directory, while the playbook was stored in `playbooks/`.

**Solution:**

We corrected the source path:

```yaml
src: ../templates/server-info.conf.j2
```

**Lesson:**

Keep track of the project directory structure and template lookup paths when organizing playbooks and templates.

### Issue 3: Reserved Variable Name

**Problem:**

The variable name `environment` generated an Ansible warning because it is a reserved variable name.

**Solution:**

We renamed it to:

```yaml
deployment_environment: production
```

**Lesson:**

Choose descriptive variable names and avoid names reserved by Ansible.

### Issue 4: Syntax Check Does Not Guarantee Template Availability

**Problem:**

A playbook can pass a YAML or syntax check while a referenced external template file is still missing or incorrectly located.

**Solution:**

We executed the playbook to verify that Ansible could actually locate and render the template.

**Lesson:**

Syntax validation and successful task execution are different checks.

## 8. Useful Commands

### Check Ansible Version

```bash
ansible --version
```

### List Inventory Hosts

```bash
ansible kubernetes -i inventory/hosts.ini --list-hosts
```

### Check Inventory Configuration

```bash
ansible-inventory -i inventory/hosts.ini --graph
```

### Test Managed Host Connectivity

```bash
ansible kubernetes -i inventory/hosts.ini -m ansible.builtin.ping
```

### Run a Playbook

```bash
ansible-playbook -i inventory/hosts.ini playbooks/audit.yml
```

### Check Playbook Syntax

```bash
ansible-playbook -i inventory/hosts.ini playbooks/audit.yml --syntax-check
```

### Execute an Ad-Hoc Command

```bash
ansible kubernetes -i inventory/hosts.ini -m ansible.builtin.command -a "hostname"
```

Note: Ansible's `command` module may report `CHANGED` by default even when the executed command only reads information. This does not necessarily mean the remote system was modified.

## 9. Current Progress

Implemented and tested:

- Ansible installed on the control node.
- Inventory configured for the Kubernetes lab.
- Managed hosts organized into inventory groups.
- Global, group-level, and host-specific variables configured.
- Variable inheritance and host-specific overrides tested.
- Server audit playbook executed successfully.
- Kubernetes configuration variables checked.
- Jinja2 template created.
- Host-specific configuration files generated on both nodes.

### Next Steps

- Verify template idempotency by running the template playbook again.
- Explore Ansible handlers and conditionals.
- Manage system packages and services.
- Automate selected Kubernetes node configuration tasks.
- Improve playbook organization and reusability.

---

## 10. Security Considerations

This repository is public.

Never commit:

- SSH private keys
- Passwords
- Access tokens
- API credentials
- Kubernetes certificates or private keys
- Other authentication secrets

The inventory in this lab contains private network addresses and host usernames. These are included intentionally as part of this public home lab documentation.

Authentication material must remain outside the repository.

---

**Project:** Home Lab – Ansible Automation  
**Environment:** Ubuntu 22.04  
**Ansible Version:** 2.17.14  
**Status:** In Progress
