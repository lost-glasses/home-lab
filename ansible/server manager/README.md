
# Ansible Server Manager

## 1. Overview

Ansible Server Manager is a modular Bash-based tool developed to simplify the management of servers in an Ansible-controlled infrastructure.

Instead of manually editing inventory files, configuring Vault identities, and checking server connectivity through separate commands, this tool provides a centralized menu-driven interface.

The project currently supports four main operations:

1. Add a new server.
2. Remove an existing server.
3. Validate an existing server.
4. List managed servers.

The tool was designed as a practical infrastructure automation project for a multi-server home lab.

### Main Goals

- Automate server registration in Ansible inventory.
- Integrate host-specific Ansible Vault identities.
- Configure SSH access when required.
- Validate connectivity and privilege escalation.
- Back up configuration files before modifications.
- Archive removed server configuration instead of permanently deleting it.
- Keep the management workflow modular and maintainable.

---

## 2. Infrastructure Environment

The Server Manager was developed and tested in an Ubuntu-based home lab.

| Hostname | IP Address | Role |
|---|---|---|
| mini | 192.168.157.128 | Control Plane |
| server3 | 192.168.157.129 | Worker |

### Software

| Component | Purpose |
|---|---|
| Ubuntu 22.04 | Operating system |
| Ansible Core 2.17.14 | Infrastructure automation |
| Bash | Server Manager implementation |
| Python 3 | Inventory and configuration processing |
| OpenSSH | Remote server connectivity |
| Ansible Vault | Secret encryption |

---

## 3. Project Architecture

The Server Manager uses a modular architecture.

The main script handles the user interface and dispatches operations to independent modules.

### Directory Structure

    ansible/
    ├── ansible.cfg
    │
    ├── inventory/
    │   ├── hosts.ini
    │   ├── group_vars/
    │   └── host_vars/
    │
    ├── scripts/
    │   ├── server-manager.sh
    │   ├── vault-password-client.py
    │   │
    │   └── modules/
    │       ├── add-server.sh
    │       ├── remove-server.sh
    │       ├── validate-server.sh
    │       └── list-servers.sh
    │
    ├── vault-passwords/
    │
    └── backups/
        ├── config-changes/
        └── removed-servers/

### Main Script

File:

    scripts/server-manager.sh

The main script displays the menu and calls the selected module.

Menu:

    ======================================
              ANSIBLE SERVER MANAGER
    ======================================

      1. Add a new server
      2. Remove an existing server
      3. Validate a server
      4. List managed servers
      5. Exit

The menu does not contain all server-management logic.

Each operation is implemented in its own script.

This separation makes the project easier to understand, test, and extend.

---

## 4. Module 1 – Add Server

File:

    scripts/modules/add-server.sh

### Purpose

Automate the registration of a new server in the Ansible environment.

Adding a server requires more than inserting a hostname and IP address into an inventory file.

The process also needs to handle SSH access, privilege escalation credentials, Vault encryption, and configuration updates.

### Workflow

1. Collect server information.
2. Validate the hostname, IP address, username, and inventory group.
3. Check whether SSH connectivity already works.
4. Reuse an existing SSH key when possible.
5. Generate a key only when required and install it if necessary.
6. Collect the remote sudo password.
7. Collect and confirm the new Vault master password.
8. Back up configuration files.
9. Create the host-specific Vault password file.
10. Encrypt the remote privilege escalation password.
11. Register the new Vault identity in `ansible.cfg`.
12. Register the host in `hosts.ini`.
13. Validate the resulting inventory.
14. Test Ansible connectivity.
15. Test privilege escalation.
16. Roll back project configuration changes if validation fails.

### SSH Handling

The tool distinguishes between three different credentials:

| Credential | Purpose |
|---|---|
| SSH login password | Used when public-key authentication must be configured |
| Remote sudo password | Used for privilege escalation |
| Vault master password | Used to encrypt and decrypt the host-specific Vault |

This distinction is important because these credentials serve different purposes.

### Existing SSH Configuration

The tool checks whether SSH access already works.

If it works, the existing key configuration is reused.

If it does not work, the tool can configure public-key authentication.

This avoids unnecessarily replacing working SSH keys.

### Vault Integration

Each newly added server receives its own Vault ID.

For example:

    newserver@scripts/vault-password-client.py

The encrypted host variables are stored under:

    inventory/host_vars/newserver/vault.yml

The corresponding Vault password file is stored under:

    vault-passwords/newserver

### Validation

The Add module performs connectivity and sudo checks after registering the server.

The validation process retries repairable failures up to three times.

If the operation cannot be completed successfully, the module attempts to restore the previous project configuration.

---

## 5. Module 2 – Remove Server

File:

    scripts/modules/remove-server.sh

### Purpose

Remove a managed server from Ansible inventory without deleting its VM or shutting it down.

The module focuses on removing the server from the Ansible management configuration.

### Workflow

1. Display managed servers.
2. Select the server to remove.
3. Identify its inventory group.
4. Back up configuration files.
5. Remove the server from `hosts.ini`.
6. Remove its Vault identity from `ansible.cfg`.
7. Move its host-specific Vault files into the archive.
8. Move its Vault password file into the archive.
9. Confirm the resulting inventory configuration.

### Archive Strategy

Instead of permanently deleting host-specific files, the project uses an archive-based approach.

This preserves configuration data for later inspection or recovery.

Example:

    backups/
    └── removed-servers/
        └── newserver/
            ├── vault.yml
            └── vault-password

### Important Design Decision

Removing a server from Ansible does not mean deleting the virtual machine.

The following actions are outside the scope of this module:

- Shutting down the VM.
- Deleting the VM.
- Removing operating-system users.
- Deleting remote SSH keys.

The module only manages the server's Ansible-side registration and related local configuration files.

---

## 6. Module 3 – Validate Server

File:

    scripts/modules/validate-server.sh

### Purpose

Check whether a managed server is correctly configured and accessible through Ansible.

The module performs three main validation stages.

### Stage 1 – Vault Validation

Checks:

- Host-specific Vault file exists.
- Corresponding Vault password file exists.
- Vault identity is configured in `ansible.cfg`.
- The Vault file can be decrypted.

A successful decryption confirms that the Vault configuration and password retrieval mechanism are working.

### Stage 2 – SSH and Ansible Connectivity

The module runs:

    ansible mini -m ping -o

Expected successful output:

    mini | SUCCESS => {"changed": false,"ping": "pong"}

The operation is retried up to three times if it fails.

### Stage 3 – Sudo Validation

The module executes:

    ansible mini -b -m command -a "id -u" -o

Expected result:

    mini | CHANGED | rc=0 | (stdout) 0

The value `0` is the root user ID on Linux.

This confirms that the remote command was executed with root privileges.

### Validation Report

Example:

    ======================================
               VALIDATION REPORT
    ======================================

    Server: mini

    [PASS] Vault
    [PASS] SSH connectivity
    [PASS] Sudo access

    RESULT: SERVER IS HEALTHY.

The validation module does not modify inventory or server configuration.

---

## 7. Module 4 – List Managed Servers

File:

    scripts/modules/list-servers.sh

### Purpose

Display all servers currently managed by Ansible.

Rather than maintaining a second manually updated server list, the module reads the actual Ansible inventory.

### Information Displayed

For each server, the module reports:

- Hostname
- Inventory group
- IP address
- SSH username
- Vault file availability
- Vault password file availability

### Implementation

The module executes:

    ansible-inventory --list

Python processes the returned JSON data.

The `_meta.hostvars` section provides host-specific variables.

The inventory group information is used to identify each host's direct group.

The module also checks the existence of:

    inventory/host_vars/<hostname>/vault.yml

and:

    vault-passwords/<hostname>

### Example Output

    ======================================
              MANAGED SERVERS
    ======================================

    Total servers: 2

    --------------------------------------
    1. mini
       Group:          control_plane
       IP:             192.168.157.128
       User:           mini
       Vault:          Available
       Password file:  Available
    --------------------------------------
    2. server3
       Group:          workers
       IP:             192.168.157.129
       User:           server3
       Vault:          Available
       Password file:  Available
    --------------------------------------

    Server listing completed.

The module only reads inventory information and checks file existence.

It does not display password contents or decrypt Vault files.

---

## 8. Problems Encountered and Solutions

The development process involved several practical challenges.

### Problem 1 – Monolithic Script Design

Putting all server-management operations into one large Bash script would make maintenance difficult.

**Solution:**

Use a main menu script with independent modules.

Each module has a single responsibility.

This makes testing and debugging more manageable.

### Problem 2 – Menu Required Every Module to Exist

The initial menu implementation checked whether all four modules existed before displaying the menu.

This prevented partially implemented modules from being tested independently.

**Solution:**

Check only the module selected by the user.

The current main script verifies the existence of the selected module before executing it.

### Problem 3 – Existing SSH Keys Could Be Replaced Unnecessarily

Generating a new SSH key for every server would be wasteful and could interfere with existing authentication.

**Solution:**

Check SSH connectivity first.

Reuse existing working authentication and configure a key only when necessary.

### Problem 4 – Different Password Types Were Confused

SSH authentication, remote sudo access, and Vault encryption require different credentials.

**Solution:**

Collect and handle each credential separately.

Store the Vault master password in its dedicated host-specific file and encrypt the remote sudo password inside the host-specific Vault.

### Problem 5 – Inventory and Vault Configuration Must Stay Consistent

Adding a host requires updates to more than one configuration file.

If one update succeeds and another fails, the project can end up in an inconsistent state.

**Solution:**

Create backups before modifying configuration files.

Perform validation after updates and use rollback logic when the Add operation fails.

### Problem 6 – Retrying Failed Validation

A temporary SSH or connectivity failure should not immediately terminate the entire workflow.

**Solution:**

Implement a retry mechanism with a maximum of three attempts.

This gives the user an opportunity to correct temporary or repairable issues.

### Problem 7 – Removing Files Permanently

Permanently deleting host-specific Vault files would make recovery difficult.

**Solution:**

Move removed server files into an archive directory instead of deleting them.

### Problem 8 – Sudo Validation Returned a False Failure

During testing, the Sudo validation command returned:

    mini | CHANGED | rc=0 | (stdout) 0

However, the script incorrectly reported that root identity could not be confirmed.

The problem was not the sudo configuration.

The command had actually succeeded.

The issue was the output-matching expression, which did not match Ansible's one-line output format.

**Solution:**

Update the regular expression to recognize:

    (stdout) 0

The corrected pattern is:

    \(stdout\)[[:space:]]+0([[:space:]]|$)

After the correction, the module correctly recognized successful root execution.

Final result:

    [PASS] Sudo access

This was an important debugging lesson: a successful command can still be reported as failed when the output parser does not match the actual command format.

---

## 9. Backup and Rollback Strategy

Configuration changes should not be performed without preserving the previous state.

The project includes dedicated backup locations:

    backups/
    ├── config-changes/
    └── removed-servers/

### Config Changes

Before modifying important configuration files, the Add and Remove workflows create backups.

Relevant files include:

- `ansible.cfg`
- `inventory/hosts.ini`

### Removed Servers

Server-specific files are archived instead of being permanently deleted.

This preserves the possibility of later recovery.

### Rollback

The Add module includes rollback logic to restore project configuration if its validation process fails.

Important limitation:

Rollback of local project files does not automatically undo every external change.

For example, an SSH public key that has already been installed on a remote server may remain there.

---

## 10. Testing and Current Status

The following table summarizes the implementation and observed testing status.

| Component | Implementation | Testing |
|---|---|---|
| Main menu | Completed | Executed |
| Add Server | Implemented | Full integration test pending |
| Remove Server | Implemented | Syntax check passed; functional test pending |
| Validate Server | Completed | Successfully tested on mini |
| List Servers | Completed | Successfully tested |
| Vault integration | Implemented | Decryption verified |
| Retry handling | Implemented in relevant modules | Further failure testing pending |
| Backup and rollback | Implemented in Add workflow | Failure scenarios need testing |

### Successful Validation on mini

The Validate module successfully reported:

    [PASS] Vault
    [PASS] SSH connectivity
    [PASS] Sudo access

    RESULT: SERVER IS HEALTHY.

### Successful Inventory Listing

The List module successfully displayed both managed servers with their IP addresses, usernames, groups, and Vault file availability.

---

## 11. Current Limitations and Future Improvements

The current implementation provides the foundation for managing Ansible servers.

Several improvements are intentionally reserved for future development.

### Planned Improvements

- Duplicate hostname detection.
- Existing server configuration updates.
- More robust inventory parsing.
- Improved recovery handling for partially completed Remove operations.
- More comprehensive failure testing.
- Better reporting and logging.
- Automated integration tests.

Duplicate detection and server updates are intentionally kept separate from the current Add and Remove implementation to avoid making the initial tool unnecessarily complex.

---

## 12. Security Considerations

The Server Manager handles sensitive infrastructure configuration.

Important rules:

- Never commit plaintext Vault password files.
- Never expose SSH private keys.
- Keep encrypted Vault files out of the public repository.
- Restrict permissions on password directories.
- Avoid printing passwords during execution.
- Back up sensitive configuration securely.
- Review `.gitignore` before committing changes.

The Server Manager is an infrastructure automation learning project and should be tested in a controlled environment before being used to manage production servers.

---

## 13. Final Result

The Server Manager provides a centralized interface for common Ansible server-management operations.

Its modular architecture separates server registration, removal, validation, and inventory reporting.

The project combines Bash automation, Python-based inventory processing, SSH authentication, Ansible Vault integration, configuration backups, and validation logic.

It is designed to grow alongside the home-lab infrastructure while keeping each management operation understandable and maintainable.
