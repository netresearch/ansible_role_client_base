# Client-Base Ansible Role

[![Molecule Tests and Linting](https://github.com/lufox-digital/ansible_role_client_base/actions/workflows/molecule.yml/badge.svg?branch=main)](https://github.com/lufox-digital/ansible_role_client_base/actions/workflows/molecule.yml)
[![Build container image](https://github.com/lufox-digital/ansible_role_client_base/actions/workflows/ghcr.yml/badge.svg?branch=main)](https://github.com/lufox-digital/ansible_role_client_base/actions/workflows/ghcr.yml)
[![Security](https://github.com/lufox-digital/ansible_role_client_base/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/lufox-digital/ansible_role_client_base/actions/workflows/security.yml)
[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD--3--Clause-blue.svg)](LICENSE)

This Ansible role provides a basic setup for Linux based clients.

Currently supported platforms:

- Ubuntu 24.04 LTS	Noble Numbat
- Ubuntu 22.04 LTS	Jammy Jellyfish

What does this role do?
- installs certificates
- installs to trusted browser certificate store
- set **IOT** number as **hostname**
- adds **admin** user account
- adds **user** account
- installs **standard software** packages and flatpaks

## Requirements
Ansible >= 2.16.0

## Role Variables

| Name           | Default Value | Description                        |
| -------------- | ------------- | -----------------------------------|
| `hostname` | `iot-xx` | Desired client hostname. |
| `domainname` | `example.com` | Client's domain name to get the FQDN. |
| `adminname` | `admin` | Desired admin name. |
| `adminpassword` | `Newpassword123$` | Client's administrator password. |
| `username` | `newuser` | Name for the new user. |
| `userpassword` | `newuserpassword` | Password for the new user. |
| `force_libssl_downgrade` | `false` | To determine if uninstalling the libssl-dev package is forced. |
| `skip_check_prompts` | `false` | To skip user prompts. Only set to true in the testplaybook. |


## Applying the role

### 1. Apply the Role Directly on the Target Machine

You can apply the Ansible role directly on the target machine by running the playbook locally. Ensure that the target machine is accessible and the necessary dependencies are installed on the local machine.

#### Prerequisites:
- Install Git and Ansible on your local machine. On modern Ubuntu (24.04+),
  installing Python packages globally is blocked by [PEP 668](https://peps.python.org/pep-0668/),
  so install Ansible inside a virtual environment:
    ```bash
    sudo apt install git python3-venv
    python3 -m venv ~/ansible-env
    source ~/ansible-env/bin/activate
    pip install --upgrade pip
    pip install 'ansible>=2.16'
    ```

#### Steps:
1. Clone `ansible_role_client_base`
    ```bash
    cd ~
    git clone https://github.com/lufox-digital/ansible_role_client_base.git
    ```

2. Navigate to the root of the project:
    ```bash
    cd ~/ansible_role_client_base
    ```

3. Run the playbook locally to apply the `ansible_role_client_base` role to the target machine:
    ```bash
    ansible-playbook example/site.yml
    ```

### 2. Apply the Role Remotely via SSH

#### Prerequisites:
- Ansible, git and sshpass installed on your local machine. As above,
  install Ansible inside a virtual environment to avoid PEP 668:
    ```bash
    sudo apt install git sshpass python3-venv
    python3 -m venv ~/ansible-env
    source ~/ansible-env/bin/activate
    pip install --upgrade pip
    pip install 'ansible>=2.16'
    ```

- **SSH server installed and configured on the target Ubuntu machine**:  
    Ensure the `openssh-server` package is installed and running:
    ```bash
    sudo apt update
    sudo apt install openssh-server
    sudo systemctl enable --now ssh
    ```

- The initial user account on the target Ubuntu machine should be **admin**
- Ensure that SSH password authentication is enabled on the target Ubuntu machine 
   ```bash
   sudo nano /etc/ssh/sshd_config
   
   PasswordAuthentication yes
   ```

- Don't forget to disable it after the role is applied
   ```bash
   sudo nano /etc/ssh/sshd_config
   
   #PasswordAuthentication yes
   ```

#### Steps:

1. Clone `ansible_role_client_base`
    ```bash
    cd ~
    git clone https://github.com/lufox-digital/ansible_role_client_base

2. Navigate to the root of the project:
    ```bash
    cd ~/ansible_role_client_base
    ```

3. Edit the `site.yml` file (if necessary) to specify the correct `hosts` and `become` settings for your remote machine.

4. Run the playbook remotely by specifying the target machine's IP address or hostname in the `-i` option:
    ```bash
    ansible-playbook example/site.yml -i <your_target_machine_ip> --ask-become-pass --ask-pass
    ```

   Replace `your_target_machine_ip` with the actual IP or hostname of the target machine. 
   The `--ask-become-pass` flag will prompt you for the password if you are using `sudo` (become).
   The `--ask-pass` flag will prompt you for **admin** user password.

   This will connect to the target machine over SSH and apply the role.

### 3. Container Usage

An example `site.yml` and a `docker-compose.yml` file are included in the project for testing purposes. These files provide a ready-made template to quickly apply the Ansible role in a containerized environment. However, you must adjust the playbook and configuration to match your specific setup.

#### What you need to adjust:
- **Hosts and Domains**: Modify the `hosts` section in `site.yml` to reflect the correct target machine IP or domain.
- **Certificates**: If your playbook requires certificates, ensure the paths and files are correctly set up in the `site.yml`.
- **Paths**: Ensure that any file paths in both `site.yml` and `docker-compose.yml` are correct for your project structure.

The initial user account on the target Ubuntu machine should be **admin**

#### To run the Ansible role from a Docker container:
Use the following command to apply the Ansible role in a container:

```bash
docker run -it -e ANSIBLE_HOST_KEY_CHECKING=false ghcr.io/lufox-digital/ansible_role_client_base:latest ansible-playbook site.yml -i <your_target_machine_ip>, --ask-pass --ask-become-pass

```
   The `--ask-become-pass` flag will prompt you for the password if you are using `sudo` (become).
   The `--ask-pass` flag will prompt you for **admin** user password.

   This will connect to the target machine over SSH and apply the role.

#### To run the Ansible role using Docker Compose
Alternatively, you can use Docker Compose to run the Ansible playbook inside a container.

```bash
docker-compose run ansible
```

## Testing

### Testing with Molecule

#### Prerequisites

* **Python**: Ensure Python is installed.
* **Docker**: Required for Molecule tests with Docker.
  * https://docs.docker.com/engine/install/
* **Ansible**: Ansible must be installed for running playbooks

```bash
sudo apt install sshpass python3
```

#### Running the tests

1. Create a Python Virtual Environment and activate it
   ```bash
   python -m venv ansible-env
   source ansible-env/bin/activate
   pip install --upgrade pip
   ```

2. Install the necessary Python packages in your virtual environment:
   ```bash
   pip install -r requirements.txt
   ```

3. Run Molecule Commands
   ```bash
   # Create: Sets up Docker containers for testing.
   molecule create

   # Converge: Applies the role to the test containers.
   molecule converge

   # Destroy: Removes Docker containers after testing.
   molecule destroy

   # Test: Runs the complete test lifecycle, including create, converge, verify, and destroy.
   molecule test
   ```

## Ubuntu Software List for Custom Installation

A curated list of essential software for Ubuntu, categorized into **General Tools/Utilities** and **Developer Tools**, with brief descriptions and relevance notes.

## General Tools/Utilities

1. **`wget`**  
   **Description**: Command-line tool for downloading files from the internet via HTTP, HTTPS, and FTP.  
   **Relevance**: Essential for scripting and downloading files in a Linux environment.

2. **`curl`**  
   **Description**: Command-line tool for transferring data using URL syntax, supporting various protocols.  
   **Relevance**: Crucial for interacting with APIs and downloading content.

3. **`p7zip-full`**  
   **Description**: A high-compression file archiver that supports multiple formats (7z, ZIP, TAR, GZ, etc.).  
   **Relevance**: Essential for handling compressed files.

4. **`chromium`**  
   **Description**: A fast, secure web browser with excellent web standards support.  
   **Relevance**: Popular choice for those who need Google account synchronization.

5. **`firefox`**  
   **Description**: Privacy-focused, open-source web browser with customizable features.  
   **Relevance**: Default browser on Ubuntu and widely supported.

6. **`bitwarden`**  
   **Description**: Open-source password manager for secure login credentials management.  
   **Relevance**: Highly recommended for secure password storage.

7. **`libreoffice`**  
   **Description**: Free, open-source office suite with tools for word processing, spreadsheets, and presentations.  
   **Relevance**: Essential for office tasks on Linux.

8. **`flameshot`**  
   **Description**: Modern screenshot tool for taking and annotating screenshots.  
   **Relevance**: Superior alternative to basic screenshot tools.

9. **`vlc`**  
   **Description**: A versatile media player supporting a wide range of audio and video formats.  
   **Relevance**: One of the best options for media playback.

10. **`element`**  
    **Description**: Secure messaging platform built on the Matrix protocol for decentralized communication.  
    **Relevance**: Essential for privacy-conscious teams.

11. **`rclone`**  
    **Description**: Command-line tool for managing cloud storage services, including Google Drive.  
    **Relevance**: Modern, robust alternative to older tools for managing cloud storage.

12. **`cifs-utils`**  
    **Description**: Utilities for mounting and managing SMB/CIFS network shares.  
    **Relevance**: Needed for connecting to legacy systems using SMB.

---

## Developer Tools

1. **`git`**  
   **Description**: Distributed version control system for tracking changes in source code.  
   **Relevance**: Fundamental tool for developers.

2. **`python3`**  
   **Description**: Python programming language for scripting, automation, and application development.  
   **Relevance**: Necessary for most development work on Ubuntu.

3. **`code` (Visual Studio Code)**  
   **Description**: Lightweight, extensible code editor supporting multiple programming languages and extensions.  
   **Relevance**: Essential for most developers.

4. **`phpstorm`**  
   **Description**: A powerful IDE for PHP development with advanced features like debugging and version control integration.  
   **Relevance**: Recommended for PHP developers; optional for others.

5. **`filezilla`**  
   **Description**: Open-source FTP client for transferring files between local machines and remote servers.  
   **Relevance**: A must-have for developers working with remote servers.

6. **`docker`**  
   **Description**: Platform for developing, deploying, and managing containerized applications.  
   **Relevance**: Crucial for developers working with microservices or containerized environments.  
   **Note**: This role does not install Docker. It is recommended to use the [geerlingguy.docker](https://github.com/geerlingguy/ansible-role-docker) role to install Docker.

7. **`wireguard`**  
   **Description**: A modern, fast, and secure VPN protocol.  
   **Relevance**: Useful for developers needing secure remote access or networking.

## License

[BSD-3-Clause](LICENSE) — Copyright (c) 2024-present, Lufox Digital GmbH and contributors.
