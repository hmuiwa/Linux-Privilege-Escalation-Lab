# 02. Lab Environment Setup

## 1. Overview

This section documents the preparation of the virtual laboratory using Oracle VirtualBox.

Two virtual machines are used: Kali Linux for security testing and Ubuntu Server as the intentionally vulnerable target.

## 2. Virtualization Platform

**Hypervisor:** Oracle VirtualBox

VirtualBox was selected because it allows multiple operating systems to run in isolated virtual environments on a single physical computer.

## 3. Virtual Machine Configuration

### 3.1 Attacker Machine

| Configuration | Details |
|---|---|
| Operating System | Kali Linux |
| Role | Attacker |
| Platform | VirtualBox |
| Network | Host-only Adapter |

### 3.2 Target Machine

| Configuration | Details |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| Role | Vulnerable target |
| RAM | 2 GB |
| CPU | 2 cores |
| Storage | 20 GB |
| Network | Host-only Adapter |

## 4. Network Isolation

The virtual machines are configured to communicate through a Host-only Adapter.

This provides communication between the virtual machines while isolating the vulnerable target from external networks.

## 5. Ubuntu Server Deployment

The Ubuntu Server installation process includes:

1. Downloading the Ubuntu Server ISO.
2. Creating a new virtual machine.
3. Allocating memory and processor resources.
4. Creating a virtual hard disk.
5. Attaching the Ubuntu installation ISO.
6. Configuring network settings.
7. Installing Ubuntu Server.
8. Installing and enabling OpenSSH Server.

## 6. Post-Installation Configuration

After installation, the target machine is updated and the required services and packages are installed.

The target is also configured with a standard user account for privilege escalation exercises.

## 7. Verification

The following commands are used to verify the environment:

```bash
hostname
```

```bash
ip a
```

```bash
uname -a
```

```bash
systemctl status ssh
```

## 8. Evidence

Screenshots to be added:

- VirtualBox VM configuration.
- Ubuntu Server installation.
- Ubuntu terminal after installation.
- Network adapter configuration.
- Target IP address.

## 9. Status

**Status:** Pending implementation evidence.

