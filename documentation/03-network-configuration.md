# 03. Network Configuration

## 1. Overview

This section documents the network configuration of the Linux Privilege Escalation Lab.

The environment uses a VirtualBox Host-only Network to allow communication between Kali Linux (attacker) and Ubuntu Server (target).

Network isolation is important because the Ubuntu machine contains intentionally vulnerable configurations that should not be accessible from external networks.

## 2. Network Architecture

The laboratory consists of two virtual machines:

| Machine | Role | Operating System |
|---|---|---|
| Kali Linux | Attacker | Kali Linux |
| Ubuntu Server | Target | Ubuntu Server 24.04 LTS |

Both virtual machines are connected to the same Host-only Adapter.

## 3. Host-only Network Configuration

The network was configured through Oracle VirtualBox.

Configuration steps:

1. Open VirtualBox.
2. Select the Ubuntu Server virtual machine.
3. Open Settings.
4. Navigate to Network.
5. Enable Network Adapter 1.
6. Select Host-only Adapter.
7. Choose the available Host-only network.
8. Repeat the configuration for Kali Linux.
9. Save the settings.

## 4. IP Address Configuration

IP addresses are assigned to both virtual machines through the Host-only network.

### Kali Linux

The following command displays the network interfaces and assigned IP addresses:

```bash
ip a
```

**Attacker IP:** To be documented after verification.

### Ubuntu Server

Run:

```bash
ip a
```

**Target IP:** To be documented after verification.

## 5. Connectivity Testing

Connectivity between the two virtual machines is tested using ICMP ping.

From Kali Linux:

```bash
ping -c 4 TARGET_IP
```

Replace `TARGET_IP` with the actual Ubuntu Server IP address.

Successful communication confirms that the virtual machines can reach each other over the Host-only network.

## 6. Network Verification

The following commands can be used to investigate network configuration.

Display routing information:

```bash
ip route
```

Display network interfaces:

```bash
ip link show
```

Display IP addresses:

```bash
hostname -I
```

## 7. Network Security Considerations

- Use an isolated Host-only network.
- Avoid exposing vulnerable services through bridged networking.
- Do not forward vulnerable services to public networks.
- Restrict access to the laboratory.
- Take VM snapshots before major configuration changes.

## 8. Evidence and Screenshots

The following evidence will be collected:

1. VirtualBox Host-only Adapter settings.
2. Kali Linux IP address.
3. Ubuntu Server IP address.
4. Successful ping test.
5. Network routing information.

## 9. Conclusion

The Host-only network provides an isolated communication environment for the laboratory.

This allows the attacker and target machines to communicate while reducing the risk of exposing intentionally vulnerable services to external networks.

**Status:** Pending verification and evidence collection.
