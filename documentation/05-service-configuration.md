# 05. Service Configuration

## 1. Overview

This section documents the services deployed on the Ubuntu Server target machine.

The services provide the attack surface for the Linux Privilege Escalation Lab. They will be used to simulate initial access, service enumeration and common Linux security weaknesses.

The main services include OpenSSH, Apache HTTP Server, NFS and Cron.

## 2. OpenSSH Server

### Description

OpenSSH provides secure remote access to Linux systems through the SSH protocol.

In this laboratory, SSH provides a remote access point through which the red team can connect to the Ubuntu target using the low-privileged `trainee` account.

### Installation

```bash
sudo apt install openssh-server -y
```

### Enable SSH

```bash
sudo systemctl enable --now ssh
```

### Verify SSH Status

```bash
sudo systemctl status ssh
```

### Check Listening Port

```bash
sudo ss -tlnp | grep ':22'
```

**Default port:** TCP 22

### Security Testing Objective

- Identify the SSH service through network scanning.
- Verify remote connectivity.
- Examine authentication logs.
- Investigate weak authentication configurations in the isolated lab.

## 3. Apache HTTP Server

### Description

Apache is a web server used to host web applications and web content.

It provides a potential initial access surface for web enumeration and vulnerability assessment exercises.

### Installation

```bash
sudo apt install apache2 -y
```

### Enable Apache

```bash
sudo systemctl enable --now apache2
```

### Verify Apache Status

```bash
sudo systemctl status apache2
```

### Verify HTTP Connectivity

From Kali Linux:

```bash
curl -I http://TARGET_IP
```

Alternatively, open the target IP in a browser.

**Default port:** TCP 80

### Security Testing Objective

- Identify the HTTP service.
- Inspect HTTP response headers.
- Perform web directory enumeration.
- Assess the web server configuration.
- Identify potential information disclosure.

## 4. NFS Server

### Description

Network File System (NFS) allows Linux systems to access shared directories over a network.

NFS is included to demonstrate the security implications of improperly configured network file shares.

### Installation

```bash
sudo apt install nfs-kernel-server -y
```

### Create a Shared Directory

```bash
sudo mkdir -p /srv/nfs/share
```

### Configure NFS Exports

Edit:

```bash
sudo nano /etc/exports
```

A deliberately insecure lab configuration will be introduced in the vulnerability implementation phase.

### Restart NFS

```bash
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
```

### Verify Exports

```bash
sudo exportfs -v
```

**Default port:** TCP/UDP 2049, depending on configuration.

### Security Testing Objective

- Discover NFS services.
- Enumerate available exports.
- Inspect access permissions.
- Assess insecure NFS configurations.

## 5. Cron Service

### Description

Cron is a Linux scheduling service that executes commands and scripts automatically at specified intervals.

It is included to demonstrate how insecure scheduled tasks can introduce privilege escalation opportunities.

### Verify Cron

```bash
sudo systemctl status cron
```

### Inspect Scheduled Tasks

```bash
cat /etc/crontab
```

```bash
ls -la /etc/cron.d/
```

### Security Testing Objective

- Identify scheduled tasks.
- Inspect script ownership and permissions.
- Investigate scripts executed with elevated privileges.
- Identify insecure writable files.

## 6. Service Verification

The following command displays listening TCP and UDP sockets:

```bash
sudo ss -tulnp
```

Services should be verified individually rather than assuming that package installation means a service is accessible.

## 7. Security Considerations

All deliberately insecure service configurations must remain inside the isolated laboratory.

The configuration should not expose vulnerable services to public networks or production environments.

## 8. Conclusion

The Ubuntu target provides multiple services for practising network reconnaissance, service enumeration and security assessment.

These services establish the foundation for the next phase, which introduces and tests intentionally vulnerable configurations.

**Status:** Pending verification and evidence collection.
