# Security Testing and Validation Evidence

## Overview

This folder contains security testing results, configuration validation, audit reports, and technical evidence collected during my Active Directory Identity and Access Management (IAM) home lab.

The purpose of this documentation is to demonstrate that implemented security controls function as intended and support enterprise identity management best practices.

## Testing Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation Pro |
| Domain Controller | DC01 |
| Client Workstation | CL01 |
| Domain | corp.example.test |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 Pro |
| Network | 192.168.75.0/24 |

## Security Testing Inventory

| Test ID | Security Test | Expected Result | Status |
|---|---|---|---|
| T01 | Network Connectivity | Successful communication | Pending |
| T02 | DNS Resolution | Domain records resolve correctly | Pending |
| T03 | Domain Controller Health | No critical errors | Pending |
| T04 | Domain Join | Workstation successfully joins domain | Pending |
| T05 | Valid User Authentication | Access granted | Pending |
| T06 | Invalid Password Authentication | Access denied | Pending |
| T07 | Disabled Account Authentication | Access denied | Pending |
| T08 | Account Lockout Policy | Account locks at configured threshold | Pending |
| T09 | Password Policy | Configured requirements enforced | Pending |
| T10 | Group Policy Application | Configured policies applied | Pending |
| T11 | Security Group Membership | Correct membership verified | Pending |
| T12 | Least Privilege Validation | Unauthorized access denied | Pending |
| T13 | Security Event Logging | Configured security events recorded | Pending |
| T14 | Privileged Account Review | Administrative access reviewed | Pending |
| T15 | Network Isolation | No direct external network access | Pending |

## Planned Evidence Files

| Filename | Description | Status |
|---|---|---|
| 01-connectivity-tests.md | Network connectivity results | Pending |
| 02-dns-validation.md | DNS resolution testing | Pending |
| 03-domain-controller-health.md | Domain controller health report | Pending |
| 04-authentication-tests.md | User authentication results | Pending |
| 05-group-policy-validation.md | Group Policy verification | Pending |
| 06-access-control-tests.md | Access control validation | Pending |
| 07-security-event-audit.md | Security event log analysis | Pending |
| 08-user-account-audit.csv | Sanitized domain user inventory | Pending |
| 09-group-membership-audit.csv | Sanitized security group inventory | Pending |
| 10-final-security-report.md | Final security assessment | Pending |

## Validation Tools and Commands

The following tools and commands will be used during testing:

- ping
- ipconfig /all
- nslookup
- Resolve-DnsName
- Test-NetConnection
- dcdiag
- Get-ADUser
- Get-ADGroup
- Get-ADGroupMember
- Get-ADDefaultDomainPasswordPolicy
- gpresult /r
- whoami /groups
- Get-WinEvent
- Windows Event Viewer

## Testing Documentation Standards

Each security test will include:

- Test identification number
- Test objective
- Date performed
- Testing procedure
- Commands executed
- Expected result
- Actual result
- Pass or fail determination
- Supporting screenshot
- Findings and recommendations
- Remediation actions, if required

## Security Control Alignment

This project will explore security practices associated with:

- NIST Cybersecurity Framework 2.0
- NIST SP 800-53 security controls
- CIS Controls
- Zero Trust security principles
- Principle of least privilege
- Identity and access management
- Security monitoring and auditing

This lab is for educational purposes and does not
represent a formal compliance certification.

## Security and Privacy

All evidence will be reviewed and sanitized before
publication.

Passwords, credentials, private keys, personal
information, and sensitive security data will not
be published.

## Testing Progress

- Total planned security tests: 15
- Completed tests: 0
- Passed tests: 0
- Failed tests: 0
- Pending tests: 15

## Final Assessment

The final security assessment will be completed
after implementation and validation of the
Active Directory home lab.

## Navigation

- [Return to Project 1](../README.md)
- [Network Architecture](../architecture/README.md)
- [Technical Documentation](../documentation/README.md)
- [Screenshot Evidence](../screenshots/README.md)
- [PowerShell Scripts](../scripts/README.md)
- [Main IAM Portfolio](https://github.com/Alclay204/iam-cybersecurity-portfolio)

---

**Trust through verification. Security through validation.**
