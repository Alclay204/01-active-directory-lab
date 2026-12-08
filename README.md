# 🛡️ Project 01: Active Directory Home Lab

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Platform](https://img.shields.io/badge/Platform-Windows%20Server-blue)
![Category](https://img.shields.io/badge/Category-IAM-green)
![Virtualization](https://img.shields.io/badge/Virtualization-VMware-orange)

## 📌 Project Overview

This project focuses on building an enterprise-style Active Directory home lab to develop practical skills in Identity and Access Management (IAM), Windows Server administration, network configuration, authentication, and access control.

The lab will simulate a corporate environment where users, computers, security groups, and organizational resources are centrally managed through Active Directory Domain Services (AD DS).

## 🎯 Project Objectives

- Build an isolated virtual enterprise environment.
- Install and configure Windows Server 2022.
- Install and configure Windows 11 Pro.
- Deploy Active Directory Domain Services.
- Configure DNS services.
- Create an Active Directory domain.
- Create organizational units (OUs).
- Create domain users and security groups.
- Join a Windows 11 workstation to the domain.
- Implement Group Policy Objects (GPOs).
- Validate domain authentication.
- Document configuration and security testing.

## 🛠️ Technologies and Tools

| Technology | Purpose |
|---|---|
| VMware Workstation Pro | Virtualization |
| Windows Server 2022 | Domain controller |
| Windows 11 Pro | Domain workstation |
| Active Directory | Centralized identity management |
| DNS | Name resolution |
| Group Policy | Security policy enforcement |
| PowerShell | Administration and automation |
| GitHub | Technical documentation |

## 🖥️ Lab Environment

| Component | Configuration |
|---|---|
| Domain Name | corp.example.test |
| NetBIOS Name | CORP |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Subnet | 192.168.75.0/24 |
| Subnet Mask | 255.255.255.0 |

## 🌐 IP Addressing

| Device | IP Address | DNS Server |
|---|---|---|
| DC01 | 192.168.75.10 | 192.168.75.10 |
| CL01 | 192.168.75.20 | 192.168.75.10 |

## 🏗️ Planned Network Architecture

```mermaid
flowchart TD
    A["VMware Workstation Pro"]
    B["VMnet2 - Host-only Network"]
    C["DC01 - Windows Server 2022"]
    D["CL01 - Windows 11 Pro"]
    E["Active Directory and DNS"]
    F["Domain Authentication"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> F
    F --> E
```

## 🏢 Simulated Corporate Departments

The Active Directory environment will contain the following organizational units:

- Information Technology
- Human Resources
- Finance
- Operations
- Security
- Workstations
- Service Accounts
- Disabled Users

## 🔐 Security Concepts

- Centralized identity management
- Authentication and authorization
- Principle of least privilege
- Role-based access control
- Password and account lockout policies
- Group Policy enforcement
- Account lifecycle management
- Network isolation

## 📋 Implementation Checklist

### Phase 1: Virtual Environment

- [ ] Configure VMware Workstation
- [ ] Create isolated virtual network
- [ ] Create Windows Server virtual machine
- [ ] Install Windows Server 2022
- [ ] Create Windows 11 virtual machine
- [ ] Install Windows 11 Pro

### Phase 2: Network Configuration

- [ ] Rename server to DC01
- [ ] Rename workstation to CL01
- [ ] Configure static IP addresses
- [ ] Configure DNS settings
- [ ] Test network connectivity
- [ ] Create baseline VM snapshots

### Phase 3: Active Directory Deployment

- [ ] Install Active Directory Domain Services
- [ ] Install and configure DNS
- [ ] Promote server to domain controller
- [ ] Create corp.example.test domain
- [ ] Verify domain controller functionality

### Phase 4: Identity Management

- [ ] Create organizational units
- [ ] Create sample employee accounts
- [ ] Create security groups
- [ ] Assign group memberships
- [ ] Configure Group Policy
- [ ] Join Windows 11 Pro to the domain

### Phase 5: Testing and Validation

- [ ] Verify DNS resolution
- [ ] Verify domain connectivity
- [ ] Test domain user authentication
- [ ] Verify Group Policy application
- [ ] Review security event logs
- [ ] Document test results

## 📸 Screenshot Evidence

Screenshots will be uploaded as each implementation step is completed.

| Screenshot | Description | Status |
|---|---|---|
| 01 | VMware Virtual Network Configuration | Pending |
| 02 | Windows Server VM Configuration | Pending |
| 03 | Windows Server Installation | Pending |
| 04 | DC01 Network Configuration | Pending |
| 05 | Windows 11 VM Configuration | Pending |
| 06 | Windows 11 Installation | Pending |
| 07 | Network Connectivity Test | Pending |
| 08 | AD DS Role Installation | Pending |
| 09 | Domain Controller Configuration | Pending |
| 10 | Organizational Units | Pending |
| 11 | Domain Users and Security Groups | Pending |
| 12 | Windows 11 Domain Join | Pending |
| 13 | Successful Domain Authentication | Pending |
| 14 | Group Policy Configuration | Pending |
| 15 | Security Testing and Validation | Pending |

## 📂 Planned Repository Structure

```text
01-active-directory-lab/
├── README.md
├── architecture/
├── documentation/
├── screenshots/
├── scripts/
└── evidence/
```

## 🧪 Security Testing

The following tests will be performed:

| Test | Expected Result |
|---|---|
| Network connectivity | Successful communication |
| DNS resolution | Domain records resolve correctly |
| Domain join | Workstation joins the domain |
| Valid user authentication | Access granted |
| Invalid user authentication | Access denied |
| Disabled account authentication | Access denied |
| Group Policy verification | Configured policies applied |

Actual test results will be documented after implementation.

## 📚 Skills Being Developed

- Active Directory administration
- Windows Server administration
- Windows client administration
- Network configuration
- DNS administration
- Identity and Access Management
- Group Policy management
- PowerShell scripting
- Virtualization
- Security troubleshooting
- Technical documentation

## 💡 Lessons Learned

This section will be updated throughout the project to document technical challenges, troubleshooting procedures, solutions, and lessons learned.

## 📊 Project Status

🟡 In Progress

## 🔒 Security Disclaimer

This project is conducted in an authorized, isolated virtual lab environment for educational and professional development purposes.

All accounts are simulated, and sensitive information will be removed from published documentation.

## 👨‍💻 Project Author

**Almetric Clay**

- Retired U.S. Army Sergeant First Class (SFC)
- ECPI University
- BS in Information and Cybersecurity Operations
- GPA: 4.00
- Expected Graduation: August 2027

## 🔗 Main Cybersecurity Portfolio

[Return to IAM Cybersecurity Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**The mission has changed, but the commitment to excellence remains the same.**
