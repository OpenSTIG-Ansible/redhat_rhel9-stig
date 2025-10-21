# RHEL 9 STIG Remediation with Ansible

This Ansible project applies the DISA Security Technical Implementation Guide (STIG) for Red Hat Enterprise Linux 9 to one or more target hosts. It uses the `ansible-role-rhel9-stig` role to perform the security hardening.

The playbook is designed to be idempotent and includes an intelligent reboot mechanism. It will only reboot the target system if the `needs-restarting` command confirms that a reboot is required after changes have been applied.

## Prerequisites

1.  **Ansible**: Ensure Ansible is installed on your control node.
2.  **Ansible Role**: The `ansible-role-rhel9-stig` role must be installed. You can install it in one of two ways:

    **a) From Ansible Galaxy (Recommended):**

    This method installs the latest stable release.
    ```bash
    ansible-galaxy install RedHatOfficial.rhel9_stig
    ```

    **b) From GitHub (Latest Development Version):**

    To install the role directly from the GitHub repository for the most up-to-date version:
    ```bash
    ansible-galaxy install git+https://github.com/RedHatOfficial/ansible-role-rhel9-stig.git
    ```

    **c) Using a `requirements.yml` file (Best Practice):**

    For better dependency management, you can define the role in a `requirements.yml` file. Create a file with this name in your project root.

    *Example `requirements.yml`:*
    ```yaml
    ---
    roles:
      # Install from Ansible Galaxy
      - name: RedHatOfficial.rhel9_stig

      # Or, uncomment the following lines to install from GitHub
      # - src: https://github.com/RedHatOfficial/ansible-role-rhel9-stig.git
      #   scm: git
      #   name: RedHatOfficial.rhel9_stig
    ```

    Then, install all the roles defined in the file with a single command:
    ```bash
    ansible-galaxy install -r requirements.yml
    ```
3.  **Inventory**: You need an Ansible inventory file that defines the hosts you want to manage.

## How to Run the Playbook

The playbook is run using the `ansible-playbook` command. You must specify the target host or group of hosts using the `--extra-vars` flag to set the `run_against` variable.

### The `run_against` Variable

This variable is mandatory and tells the playbook which hosts from your inventory to target. You can specify a single host, a group of hosts, or all hosts.

### Examples

Here are some examples of how to run the playbook, assuming you have an inventory file named `inventory.ini`.

**1. Run against a single host:**

To run the STIG remediation on a single server named `webserver01`:

```bash
ansible-playbook -i inventory.ini main.yml --extra-vars "run_against=webserver01"
```

**2. Run against a group of hosts:**

If your inventory defines a group called `db_servers`, you can run the playbook on all hosts in that group:

```bash
ansible-playbook -i inventory.ini main.yml --extra-vars "run_against=db_servers"
```

**3. Run against all hosts in the inventory:**

To target every host defined in your inventory file:

```bash
ansible-playbook -i inventory.ini main.yml --extra-vars "run_against=all"
```

## Intelligent Reboot Mechanism

This playbook avoids unnecessary reboots. After the STIG role has been applied, it performs the following steps:

1.  **Installs `yum-utils`**: Ensures the `needs-restarting` command is available.
2.  **Checks for Reboot**: Runs `needs-restarting -r` to determine if a reboot is necessary.
3.  **Logs Reasons**: If a reboot is required, it runs `needs-restarting -s` to capture which services or processes triggered the need for a reboot and displays this information in the playbook output.
4.  **Conditional Reboot**: The system is only rebooted if the check in step 2 confirms it is required.

## Using Tags to Control Execution

This role has a comprehensive tagging system that allows you to run only specific parts of the STIG. This is useful for applying a partial configuration or for skipping controls that you know will cause issues in your environment.

You can control which tasks to run using the `--tags` (or `-t`) and `--skip-tags` flags.

### Available Tags

The tags listed below are common examples and not an all-inclusive list. The role contains many other tags, often corresponding to specific security control identifiers, that can be used for more granular control.

*   **Severity**: Tasks are tagged with `high`, `medium`, or `low`.
*   **Disruption**: Tasks are tagged with their potential impact, such as `reboot_required`.

### Tag Usage Examples

**1. Run only high-severity tasks:**

This is useful for quickly hardening a system against the most critical vulnerabilities.

```bash
ansible-playbook -i inventory.ini main.yml --extra-vars "run_against=all" --tags "high"
```

**2. Run all high and medium severity tasks, but skip any that require a reboot:**

You can combine tags to create very specific plays.

```bash
ansible-playbook -i inventory.ini main.yml --extra-vars "run_against=all" --tags "high,medium" --skip-tags "reboot_required"
```
