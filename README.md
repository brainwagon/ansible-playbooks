# Ansible Playbooks

This repository contains a collection of Ansible playbooks for various system administration tasks.

## Playbooks

*   **apt.yml**: Updates the apt cache and upgrades all packages on Debian/Ubuntu systems.
*   **docker.yml**: Installs Docker and Docker Compose.
*   **installs.yml**: A general playbook for installing a list of specified packages.
*   **reboot.yml**: Reboots all hosts in the `pis` inventory group.

## Usage

To use these playbooks, you will need to have Ansible installed and an inventory file configured.

**Note:** The `inventory` file is not included in this repository for security reasons. You will need to create your own.

### Host Key Checking

When you run a playbook for the first time, you may get an error about the authenticity of the host not being established. This is because the host's SSH key is not in your `known_hosts` file.

To fix this, you can use the `ssh-keyscan` command to add the host keys to your `known_hosts` file. You can do this for all the hosts in your inventory with the following command:

```bash
ssh-keyscan -f inventory >> ~/.ssh/known_hosts
```

### Passwordless Sudo

These playbooks require root privileges to run. To allow Ansible to run these playbooks without asking for a password, you should configure passwordless sudo for the `pi` user on each of your remote machines.

To do this, SSH into each of your remote machines and run the following command:

```bash
echo 'pi ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/010_pi-nopasswd
```

This will allow the `pi` user to run sudo commands without a password, which is necessary for Ansible to work correctly.

**Example:**

```bash
# Run the apt playbook against all hosts in your inventory
ansible-playbook -i inventory playbooks/apt.yml

# Run the docker playbook against a specific host
ansible-playbook -i inventory -l my-docker-host playbooks/docker.yml

# Reboot all hosts in the pis inventory group
ansible-playbook -i inventory playbooks/reboot.yml
```
