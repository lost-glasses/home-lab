
# Ansible Package Management – Download Tree

## 1. Overview

This document describes the use of Ansible for package management across multiple Linux servers.

As part of the home-lab automation project, a package-management playbook was created to automate package installation on managed hosts.

The initial task focused on installing the `tree` utility on both the control-plane and worker servers.

The goal was to replace repetitive manual package installation with a centralized, repeatable Ansible workflow.

### Objectives

- Automate package installation.
- Manage packages across multiple hosts.
- Understand Ansible playbook structure.
- Use privilege escalation for system-level operations.
- Observe how Ansible handles package state.
- Verify changes across managed servers.

---

## 2. Infrastructure Environment

The playbook targets the following servers:

| Hostname | IP Address | Inventory Group |
|---|---|---|
| mini | 192.168.157.128 | control_plane |
| server3 | 192.168.157.129 | workers |

Both servers run Ubuntu 22.04.5 LTS.

Ansible Core version:

    2.17.14

The hosts are managed through the project's Ansible inventory.

---

## 3. Playbook Location

The playbook is stored at:

    playbooks/package-management.yml

This playbook is responsible for package-management operations across the managed Kubernetes infrastructure.

---

## 4. Playbook Implementation

The initial package-management task installs the `tree` utility.

Example implementation:

    ---
    - name: Manage packages on Kubernetes servers
      hosts: kubernetes
      become: true

      tasks:
        - name: Install tree utility
          ansible.builtin.apt:
            name: tree
            state: present
            update_cache: true

Note:

This is the documented task structure for the tree installation workflow. The actual project file should remain the source of truth if additional tasks or different options have been added.

---

## 5. Understanding the Playbook

### Play Name

    - name: Manage packages on Kubernetes servers

Provides a readable description of the play.

### Target Hosts

    hosts: kubernetes

The `kubernetes` group is defined in the inventory.

It includes:

- `control_plane`
- `workers`

Because both groups are children of `kubernetes`, the play targets both servers.

### Privilege Escalation

    become: true

Package installation requires administrative privileges.

Ansible uses privilege escalation to execute the package-management task with the required permissions.

### Task Name

    - name: Install tree utility

A descriptive name for the operation.

Task names make playbook output easier to understand.

### Ansible APT Module

    ansible.builtin.apt:

This module manages packages on Debian-based distributions, including Ubuntu.

### Package Name

    name: tree

Specifies the package to install.

### Desired State

    state: present

Ensures that the package is installed.

If the package is already installed, Ansible does not need to install it again.

This is an example of idempotent automation.

### Package Cache

    update_cache: true

Updates the APT package cache before the package operation.

This helps Ansible use current package information when resolving the requested package.

---

## 6. Execution

The playbook can be executed from the Ansible project directory:

    ansible-playbook playbooks/package-management.yml

Ansible reads the configured inventory and executes the play against the hosts in the `kubernetes` group.

Because `become: true` is enabled, the operation requires working privilege escalation credentials.

The project's host-specific Vault configuration provides the required encrypted credentials.

---

## 7. Execution Results

During the initial tree installation test, Ansible executed the task against both managed hosts.

The observed result was:

- `mini`: package already in the desired state or no change required.
- `server3`: package installation resulted in a change.

This demonstrates an important property of Ansible:

Different hosts can produce different task results while receiving the same desired-state configuration.

### Understanding Ansible Task Status

| Status | Meaning |
|---|---|
| OK | The host is already in the desired state |
| CHANGED | Ansible made a change |
| FAILED | The task could not complete successfully |
| UNREACHABLE | Ansible could not connect to the host |
| SKIPPED | The task was not executed |

An `OK` result is not an error.

It often means that the requested package was already installed.

---

## 8. Idempotency

One of the most important concepts demonstrated by this playbook is idempotency.

The package task declares the desired state:

    state: present

It does not simply run an installation command unconditionally.

Instead, Ansible checks whether the requested package is already installed.

If it is installed:

    OK

If it needs to be installed:

    CHANGED

Running the same playbook again should normally result in no additional package changes.

This makes Ansible suitable for repeatable infrastructure management.

---

## 9. Verification

After executing the playbook, the package can be checked on each server.

Using Ansible:

    ansible kubernetes -b -m command -a "tree --version"

This verifies that the executable is available on the managed hosts.

Alternatively, check the package database:

    ansible kubernetes -b -m command -a "dpkg-query -W tree"

The expected result is that both hosts report the installed `tree` package.

---

## 10. Problems and Troubleshooting

### Problem 1 – Package Installation Requires Administrative Privileges

Installing system packages requires elevated permissions.

**Solution:**

Use:

    become: true

This allows Ansible to perform the package operation with administrative privileges.

### Problem 2 – Package Information May Be Outdated

APT may not have current package metadata.

**Solution:**

Use:

    update_cache: true

This updates the package cache before installation.

### Problem 3 – Different Hosts Have Different Package States

One host may already have the package while another does not.

This can produce different Ansible results.

**Solution:**

Use declarative package management:

    state: present

Ansible checks each host independently and applies only the changes required to reach the desired state.

---

## 11. Why This Matters

Package management is a basic but important infrastructure automation task.

The same approach can be extended to manage packages across larger environments.

Examples include:

- Installing diagnostic utilities.
- Managing monitoring agents.
- Installing system dependencies.
- Maintaining a consistent package baseline.
- Removing unwanted packages.
- Updating selected software.

The playbook provides a starting point for more advanced configuration-management workflows.

---

## 12. Current Status

| Item | Status |
|---|---|
| Package-management playbook | Implemented |
| Target inventory group | kubernetes |
| Tree installation task | Executed |
| mini | Successful |
| server3 | Successful |
| Privilege escalation | Used |
| Multi-host execution | Verified |

---

## 13. Final Result

The package-management playbook successfully demonstrated how Ansible can manage software installation across multiple Linux servers from a single control node.

The task also introduced practical concepts such as:

- Inventory groups
- Ansible modules
- Privilege escalation
- APT package management
- Desired state
- Idempotency
- Multi-host execution

This provides a foundation for expanding the project into a more comprehensive Linux server configuration-management system.
