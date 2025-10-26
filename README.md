# Ansible Playbooks

This repository contains a collection of Ansible playbooks for various system administration tasks.

## Playbooks

*   **apt.yml**: Updates the apt cache and upgrades all packages on Debian/Ubuntu systems.
*   **docker.yml**: Installs Docker and Docker Compose.
*   **installs.yml**: A general playbook for installing a list of specified packages.

## Usage

To use these playbooks, you will need to have Ansible installed and an inventory file configured.

**Note:** The `inventory` file is not included in this repository for security reasons. You will need to create your own.

**Example:**

```bash
# Run the apt playbook against all hosts in your inventory
ansible-playbook -i inventory playbooks/apt.yml

# Run the docker playbook against a specific host
ansible-playbook -i inventory -l my-docker-host playbooks/docker.yml
```