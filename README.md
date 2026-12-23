<h1 align="center">NMG – Enterprise Active Directory Infrastructure Deployment</h1>

<h3 align="center">
Identity &amp; Access Management | Enterprise Identity Infrastructure
</h3>

<hr>

### Executive Summary

This is an implementation of a centralized identity infrastructure to support secure authentication, identity administration, access management, and future identity lifecycle automation.

This project establishes the foundational Active Directory environment required to support the organization's enterprise IAM modernization program.

### Business Problem

The organization lacks a centralized directory infrastructure for managing enterprise identities and controlling access to organizational resources.

The absence of centralized identity management creates challenges related to account administration, authentication, access policy enforcement, and identity lifecycle management.

### Business Impact

- Inconsistent identity administration
- Increased risk of unauthorized access
- Inefficient account provisioning and deprovisioning
- Limited visibility into user accounts and access permissions
- Inconsistent enforcement of security policies
- Increased administrative overhead
- Limited ability to implement enterprise identity governance

### Business Requirements

- Establish a centralized identity directory.
- Support domain-based authentication.
- Enable centralized administration of users, groups, and computers.
- Establish a controlled network environment for identity services.
- Support future implementation of role-based access controls.
- Support future identity lifecycle automation.
- Maintain technical documentation and implementation evidence.

### Project Scope

#### In Scope

- Microsoft Hyper-V infrastructure
- Windows Server deployment
- Virtual network configuration
- Static IP addressing
- Network Address Translation (NAT)
- Active Directory Domain Services installation
- Domain Controller promotion
- Active Directory forest and domain creation
- Domain Controller health validation
- Technical documentation and implementation evidence

#### Out of Scope

- Employee account provisioning
- Role-Based Access Control implementation
- Group Policy security hardening
- Microsoft Entra ID integration
- Okta integration
- Privileged Access Management
- High availability and disaster recovery

### Proposed Solution

Deploy Active Directory Domain Services (AD DS) on a Windows Server virtual machine hosted within Microsoft Hyper-V.

The proposed solution establishes the NMG.com Active Directory forest and domain, providing a centralized directory infrastructure for enterprise identity administration and authentication.

The environment will serve as the foundation for subsequent IAM implementations, including user provisioning, access governance, role-based access control, hybrid identity integration, and identity lifecycle automation.

### Technologies Used

- Microsoft Hyper-V
- Windows Server
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- Windows Server Manager
- PowerShell
- Command Prompt
- Domain Name System (DNS)
- Network Address Translation (NAT)
- DCDiag

### Technical Environment

| Component | Configuration |
| --- | --- |
| Organization | Northstar Medical Group |
| Hypervisor | Microsoft Hyper-V |
| Operating System | Windows Server |
| Domain Controller | NMG-DC01 |
| Domain | NMG.com |
| NetBIOS Name | NMG |
| Network Type | Internal Virtual Switch |
| Subnet | 192.168.100.0/24 |
| Default Gateway | 192.168.100.1 |
| Server IP Address | 192.168.100.10 |
| Network Translation | NAT |

### Technical Architecture

The proposed architecture consists of a Windows host running Microsoft Hyper-V, an internal virtual switch, and a Windows Server virtual machine designated as the organization's Domain Controller.

The virtual network supports communication between infrastructure components, while Active Directory and DNS provide centralized directory and authentication services.

### Technical Implementation

#### Phase 1 – Virtual Infrastructure and Networking

- Configure Microsoft Hyper-V.
- Deploy the Windows Server virtual machine.
- Configure virtual hardware resources.
- Configure the server hostname.
- Establish an internal virtual switch.
- Configure static IP addressing and NAT.
- Validate network connectivity.

#### Phase 2 – Active Directory Deployment

- Install Active Directory Domain Services.
- Promote Windows Server to a Domain Controller.
- Establish a new Active Directory forest.
- Configure the NMG.com domain.
- Configure Directory Services Restore Mode.
- Complete prerequisite validation.
- Restart the server.
- Verify domain administrator authentication.
- Verify Active Directory functionality.

#### Phase 3 – Documentation and Validation

- Verify Active Directory Domain Services installation.
- Verify the NMG.com domain in Active Directory Users and Computers.
- Execute DCDiag health diagnostics.
- Capture implementation and validation evidence.
- Document the final Domain Controller configuration.

### Security Controls

This implementation establishes the infrastructure necessary to support the following enterprise IAM controls:

- Centralized identity administration
- Domain-based authentication
- Directory-based authorization
- Centralized access policy enforcement
- Administrative account management
- Identity infrastructure monitoring

Additional IAM controls will be implemented in subsequent projects.

### Testing and Acceptance Criteria

| Validation Activity | Expected Result | Status |
| --- | --- | --- |
| Virtual machine verification | Windows Server operational | Pending verification |
| Static IP verification | Assigned IP correctly configured | Pending verification |
| Network connectivity | Required network communication successful | Pending |
| AD DS installation | Role successfully installed | Pending |
| Domain Controller promotion | Server successfully promoted | Pending |
| Domain authentication | Domain administrator login successful | Pending |
| Active Directory verification | NMG.com visible in ADUC | Pending |
| Domain Controller health | No unresolved critical diagnostic failures | Pending |

### Troubleshooting

Technical issues encountered during implementation are documented with their symptoms, diagnostic commands, investigation results, root causes, corrective actions, and retesting evidence.

### Implementation Evidence

Supporting screenshots, technical documentation, diagnostic outputs, and configuration records are maintained within the repository.

### Expected Business Outcomes

- Centralized enterprise identity infrastructure
- Consistent domain-based authentication
- Improved identity administration capabilities
- Foundation for centralized access management
- Readiness for identity lifecycle automation
- Improved visibility into directory infrastructure

### Known Limitations

- Single Domain Controller architecture
- Simulated enterprise environment
- No production workloads
- No high availability or disaster recovery configuration
- No cloud identity integration within the current scope

### Future Enhancements

- Organizational unit design
- User and security group administration
- Role-Based Access Control
- Group Policy management
- Automated identity lifecycle management
- Microsoft Entra ID integration
- Identity governance and privileged access management

### Repository Structure

| Directory | Description |
| --- | --- |
| Documentation/ | Requirements, architecture, implementation procedures and technical records |
| Evidence/ | Implementation and validation screenshots |
| Logs/ | Diagnostic outputs and health check results |
| Scripts/ | PowerShell configuration and validation scripts, where applicable |

### Project Status

**In Progress**

### Disclaimer

This is a fictional healthcare organization used to simulate enterprise Identity and Access Management scenarios. This project is implemented within a controlled virtual environment and does not involve production systems or real patient information.
