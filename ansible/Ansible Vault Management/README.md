
# Ansible Vault – Host-Specific Secret Management

## 1. Overview

Ansible Vault is used to encrypt sensitive information such as privilege escalation passwords and other credentials required by managed servers.

During the development of this home-lab automation project, a host-specific Vault management system was implemented.

Instead of relying on a single shared Vault password or manually entering passwords during every Ansible execution, each managed server has its own Vault ID and password file.

The goal was to make secret management:

- Host-specific
- Automated
- Easier to maintain
- Suitable for multi-server environments
- Safer than storing plaintext credentials in inventory files

The implementation uses:

- Ansible Vault
- Vault IDs
- A custom Vault password client
- Host-specific encrypted variables
- Restricted filesystem permissions

---

## 2. Initial Problem

Initially, managing credentials across multiple servers was inconvenient.

The project had two managed servers:

| Hostname | IP Address | Role |
|---|---|---|
| mini | 192.168.157.128 | Control Plane |
| server3 | 192.168.157.129 | Worker |

Each server required its own privilege escalation password.

Several problems needed to be addressed.

### Problem 1: Repeated Password Prompts

Manually entering Vault passwords during Ansible operations was not a convenient approach.

For example, running playbooks or inspecting encrypted variables could require additional password input.

This became increasingly inconvenient as the number of managed servers grew.

**Solution:**

Use Ansible Vault password files and a custom password client to retrieve the correct password automatically.

### Problem 2: Shared Vault Passwords

Using one password for every server would make credential management less flexible.

Each host should have an independent Vault password.

**Solution:**

Assign a unique Vault ID to each managed server.

For example:

- mini → Vault ID: mini
- server3 → Vault ID: server3

This allows each server's encrypted variables to be managed independently.

### Problem 3: How Can Ansible Find the Correct Password?

Ansible needs to know which password should be used when decrypting a Vault file.

Manually specifying password files for every operation would make automation unnecessarily complicated.

**Solution:**

Implement a custom Vault password client that receives the requested Vault ID and retrieves the corresponding password file.

---

## 3. Final Architecture

Each managed server has:

1. A unique Vault ID.
2. An encrypted `vault.yml` file.
3. A corresponding password file.
4. An entry in Ansible's Vault identity configuration.

Architecture:

    Ansible Playbook
          |
          v
    Ansible Configuration
          |
          v
    Vault Identity List
          |
          v
    Vault Password Client
          |
          v
    Requested Vault ID
          |
          +----------------------+
          |                      |
          v                      v
       mini                   server3
          |                      |
          v                      v
    vault-passwords/       vault-passwords/
         mini                  server3
          |                      |
          v                      v
    Encrypted Vault        Encrypted Vault
    inventory/host_vars/   inventory/host_vars/
       mini/vault.yml        server3/vault.yml

The password client selects the password file based on the Vault ID requested by Ansible.

The password itself is never intentionally printed to the terminal.

---

## 4. Project Structure

The relevant project structure is:

    ansible/
    ├── ansible.cfg
    │
    ├── inventory/
    │   ├── hosts.ini
    │   │
    │   ├── group_vars/
    │   │   ├── all.yml
    │   │   └── kubernetes.yml
    │   │
    │   └── host_vars/
    │       ├── mini/
    │       │   └── vault.yml
    │       │
    │       └── server3/
    │           └── vault.yml
    │
    ├── scripts/
    │   └── vault-password-client.py
    │
    └── vault-passwords/
        ├── mini
        └── server3

Important:

- `vault.yml` contains encrypted Ansible variables.
- `vault-passwords/mini` contains the password used for the mini Vault.
- `vault-passwords/server3` contains the password used for the server3 Vault.
- The password client retrieves the correct password based on the Vault ID.

Sensitive files must not be committed to the public repository.

---

## 5. Vault Password Files

Separate password files were created for each host.

    vault-passwords/
    ├── mini
    └── server3

Each file contains the corresponding Vault master password.

These files are plaintext password files, so filesystem permissions are important.

The following commands were used:

    chmod 700 vault-passwords

    chmod 600 vault-passwords/mini
    chmod 600 vault-passwords/server3

Explanation:

- `700` allows only the owner to access the password directory.
- `600` allows only the owner to read and write the password files.
- Other users cannot access these files through normal filesystem permissions.

These permissions reduce accidental exposure but do not replace proper operating-system security.

---

## 6. Custom Vault Password Client

A custom Python script was created to automate password retrieval.

File:

    scripts/vault-password-client.py

Implementation:

    #!/usr/bin/env python3

    import argparse
    import sys
    from pathlib import Path

    VAULT_PASSWORD_DIR = (
        Path(__file__).resolve().parent.parent / "vault-passwords"
    )

    parser = argparse.ArgumentParser()
    parser.add_argument("--vault-id", required=True)

    args = parser.parse_args()

    vault_id = args.vault_id

    password_file = VAULT_PASSWORD_DIR / vault_id

    if not password_file.is_file():
        sys.exit(
            f"Error: No password file found for Vault ID: {vault_id}"
        )

    print(password_file.read_text().rstrip("\n"))

### How It Works

**Step 1 – Receive the Vault ID**

Ansible invokes the script and passes the requested Vault ID through:

    --vault-id mini

**Step 2 – Locate the Password Directory**

The script calculates the password directory relative to its own location.

This avoids depending on the current working directory.

**Step 3 – Select the Matching File**

For the Vault ID `mini`, the script looks for:

    vault-passwords/mini

For the Vault ID `server3`, it looks for:

    vault-passwords/server3

**Step 4 – Validate the File**

If the requested password file does not exist, the script exits with an error.

**Step 5 – Return the Password**

The password is written to standard output so Ansible can consume it.

The script does not intentionally display the password as part of its normal status messages.

---

## 7. Ansible Configuration

The following configuration was added to `ansible.cfg`:

    [defaults]
    inventory = ./inventory/hosts.ini
    vault_id_match = true
    vault_identity_list = mini@scripts/vault-password-client.py, server3@scripts/vault-password-client.py

### Configuration Explanation

**inventory**

Defines the default Ansible inventory file.

**vault_id_match**

Enables Vault ID matching so Ansible can use the Vault ID label when selecting the appropriate identity.

**vault_identity_list**

Defines the Vault IDs and their corresponding password clients.

The configuration contains two identities:

    mini@scripts/vault-password-client.py

    server3@scripts/vault-password-client.py

When Ansible needs the `mini` Vault password, it invokes the client with the `mini` ID.

When it needs the `server3` Vault password, it invokes the client with the `server3` ID.

This eliminates the need to manually specify the password file in every Vault operation.

---

## 8. Migrating Existing Vault Files to Vault IDs

The existing Vault files were initially created without host-specific Vault ID labels.

To make them compatible with the new identity configuration, they needed to be rekeyed.

Before making changes, backups of the existing encrypted files were created.

The existing files were:

    inventory/host_vars/mini/vault.yml

    inventory/host_vars/server3/vault.yml

### Rekeying the mini Vault

    ansible-vault rekey \
      --vault-password-file vault-passwords/mini \
      --new-vault-id mini@scripts/vault-password-client.py \
      inventory/host_vars/mini/vault.yml

### Rekeying the server3 Vault

    ansible-vault rekey \
      --vault-password-file vault-passwords/server3 \
      --new-vault-id server3@scripts/vault-password-client.py \
      inventory/host_vars/server3/vault.yml

The rekey operation successfully updated both files.

The resulting Vault headers use the labeled format:

    $ANSIBLE_VAULT;1.2;AES256;mini

    $ANSIBLE_VAULT;1.2;AES256;server3

The labels identify which Vault ID is associated with each encrypted file.

Important:

Rekeying changes the encryption metadata and password protection of an existing Vault file. It does not mean that the encrypted file should be treated as public.

---

## 9. Verification and Testing

After configuring the password client and Vault identities, the system was tested.

### Test 1 – Inspect Vault Configuration

    ansible-config dump --only-changed

This helps verify that custom Ansible settings are being loaded.

### Test 2 – Inspect the Vault Header

    head -n 1 inventory/host_vars/mini/vault.yml

Expected format:

    $ANSIBLE_VAULT;1.2;AES256;mini

For server3:

    head -n 1 inventory/host_vars/server3/vault.yml

Expected format:

    $ANSIBLE_VAULT;1.2;AES256;server3

### Test 3 – Decrypt the mini Vault

    ansible-vault view \
      --vault-id mini@scripts/vault-password-client.py \
      inventory/host_vars/mini/vault.yml

### Test 4 – Decrypt the server3 Vault

    ansible-vault view \
      --vault-id server3@scripts/vault-password-client.py \
      inventory/host_vars/server3/vault.yml

Both Vault files were successfully decrypted through their corresponding password clients.

This confirmed that:

- The Vault IDs were correctly configured.
- The password client received the expected ID.
- The correct password file was selected.
- The encrypted files could be decrypted successfully.

---

## 10. Problems Encountered and Solutions

This section documents the actual implementation issues and their resolutions.

### Issue 1 – Incorrect Vault Configuration Option

During configuration, an incorrect option name was used:

    vault_identity_match

The correct option is:

    vault_id_match

**Solution:**

Correct the option name in `ansible.cfg`.

The final configuration uses:

    vault_id_match = true

This avoids configuration errors caused by an invalid setting.

### Issue 2 – Vault Identity Configuration

The Vault identity configuration needed to support multiple independent hosts.

**Solution:**

Use `vault_identity_list` with one identity per host:

    vault_identity_list = mini@scripts/vault-password-client.py, server3@scripts/vault-password-client.py

This allows Ansible to invoke the same password client with different Vault IDs.

### Issue 3 – Existing Vault Files Had No Host-Specific Labels

The existing encrypted files needed to be migrated to the new host-specific identity model.

**Solution:**

Use `ansible-vault rekey` with `--new-vault-id` for each host.

Both existing files were successfully rekeyed.

### Issue 4 – Automatic Password Retrieval

Manually entering Vault passwords for every operation was not suitable for the desired workflow.

**Solution:**

Implement the Python password client and configure it through `vault_identity_list`.

Ansible can now request the appropriate password automatically.

### Issue 5 – Keeping Credentials Out of the Repository

The project is maintained in a public GitHub repository.

Publishing password files or other sensitive credentials would expose the infrastructure.

**Solution:**

Keep the password directory and encrypted host Vault files out of Git.

Use `.gitignore` rules to prevent accidental commits.

---

## 11. Security Considerations

The Vault implementation separates encrypted secrets from the automation code.

The following files must remain private:

    vault-passwords/mini

    vault-passwords/server3

    inventory/host_vars/mini/vault.yml

    inventory/host_vars/server3/vault.yml

Recommended `.gitignore` entries:

    /vault-passwords/
    /inventory/host_vars/*/vault.yml

Important security notes:

- Never commit plaintext Vault passwords.
- Do not publish private credentials in README files.
- Do not print password contents in scripts or debugging output.
- Restrict password file permissions.
- Keep backups of encrypted Vault files secure.
- Remember that an encrypted Vault file is only as secure as the password protecting it.
- Keep a secure backup of the Vault password files. Losing them can make the encrypted data unrecoverable.
- Do not assume that `.gitignore` removes files that were already committed. Previously tracked secrets require separate remediation.

---

## 12. Current Implementation Status

| Component | Status |
|---|---|
| Host-specific Vault IDs | Implemented |
| Separate password files | Implemented |
| Python Vault password client | Implemented |
| Ansible Vault identity configuration | Implemented |
| Existing Vault migration | Completed |
| mini Vault decryption test | Passed |
| server3 Vault decryption test | Passed |
| Filesystem permission configuration | Applied |
| Public repository exclusions | Required |

---

## 13. Final Result

The project now uses a host-specific Ansible Vault management design.

Each managed server has its own Vault ID and encrypted variables.

A custom Python client automatically retrieves the correct Vault password based on the requested identity.

This removed the need for repeated manual password entry during normal Ansible operations and made the secret-management workflow easier to extend when adding more managed servers.

The implementation provides a foundation for managing credentials across a growing Ansible-managed infrastructure.
