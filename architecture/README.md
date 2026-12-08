# Network Architecture

This folder contains the network architecture and infrastructure design for my Active Directory IAM home lab.

## Planned Lab Configuration

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Domain | corp.example.test |
| Subnet | 192.168.75.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | None |

## IP Addressing

| Device | Operating System | IP Address | DNS |
|---|---|---|---|
| DC01 | Windows Server 2022 | 192.168.75.10 | 192.168.75.10 |
| CL01 | Windows 11 Pro | 192.168.75.20 | 192.168.75.10 |

## Network Topology

```mermaid
flowchart TD
    A["VMware Workstation Pro"]
    B["VMnet2 - Host-only Network"]
    C["DC01 - 192.168.75.10"]
    D["CL01 - 192.168.75.20"]
    E["Active Directory and DNS"]

    A --> B
    B --> C
    B --> D
    C --> E
    D -->|Domain Authentication| C
```

## Security Design

- Isolated virtual network
- Centralized authentication
- Internal DNS resolution
- Static IP addressing
- No direct internet access during normal lab operation
- Principle of least privilege

## Planned Deliverables

- [ ] Network topology diagram
- [ ] VMware network configuration
- [ ] IP addressing documentation
- [ ] Server and workstation configuration
- [ ] Network connectivity validation

## Status

In Progress - Architecture design and implementation.

[Return to Project 1](../README.md)
