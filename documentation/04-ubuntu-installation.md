# 04. Ubuntu Server Installation and Configuration

## 1. Overview

Ubuntu Server 24.04 LTS was selected as the target operating system for the Linux Privilege Escalation Lab.

The objective is to establish a functional Linux server that will later be configured with intentionally vulnerable services and security misconfigurations.

## 2. Ubuntu Server Installation

The installation process involves:

1. Downloading the Ubuntu Server 24.04 LTS ISO.
2. Creating a virtual machine in VirtualBox.
3. Allocating system resources.
4. Attaching the Ubuntu ISO.
5. Configuring the virtual network.
6. Installing Ubuntu Server.
7. Creating an administrator account.
8. Installing OpenSSH Server.

Official download:

https://ubuntu.com/download/server

## 3. System Update

After installation, the system package repositories were updated.

```bash
sudo apt update
sudo apt upgrade -y
```

This ensures the operating system has the latest available package updates at the time of setup.

## 4. Installing Required Packages

The following packages are required for the laboratory:

```bash
sudo apt install -y \
openssh-server \
apache2 \
nfs-kernel-server \
cron \
sudo \
net-tools \
curl \
wget \
gcc \
make
```

These packages provide the services and utilities needed for subsequent security exercises.

## 5. Enabling Services

Enable SSH:

```bash
sudo systemctl enable --now ssh
```

Enable Apache:

```bash
sudo systemctl enable --now apache2
```

Enable Cron:

```bash
sudo systemctl enable --now cron
```

Verify service status:

```bash
sudo systemctl status ssh
sudo systemctl status apache2
sudo systemctl status cron
```

## 6. Creating a Low-Privileged User

A standard user account is created to simulate an attacker who has obtained initial access to the target.

```bash
sudo adduser trainee
```

Verify the account:

```bash
id trainee
```

Check group membership:

```bash
groups trainee
```

The account should not have unnecessary administrative privileges.

## 7. System Information Gathering

The following commands are used to collect basic system information.

Operating system:

```bash
cat /etc/os-release
```

Kernel version:

```bash
uname -r
```

Hostname:

```bash
hostname
```

System architecture:

```bash
uname -m
```

## 8. SSH Verification

Verify that the SSH service is running:

```bash
sudo systemctl status ssh
```

Test remote access from Kali Linux:

```bash
ssh trainee@TARGET_IP
```

Replace TARGET_IP with the actual Ubuntu Server IP address.

## 9. Conclusion

Ubuntu Server has been prepared as the target environment for the Linux Privilege Escalation Lab.

The next phase involves introducing controlled security misconfigurations and documenting their security implications.

**Status:** Pending implementation evidence.
