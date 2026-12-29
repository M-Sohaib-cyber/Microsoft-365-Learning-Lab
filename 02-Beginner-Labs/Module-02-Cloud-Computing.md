# Module 02 — Cloud Computing Fundamentals

## 1. Lab Overview

| Property | Details |
|---|---|
| Lab ID | M365-B02 |
| Date | 2 December 2026 |
| Level | Beginner |
| Environment | Microsoft Azure product catalogue and Enterprise IT Lab |
| Lab type | Conceptual architecture and troubleshooting scenarios |
| Cost | £0 |
| Status | Completed with documented limitations |

## 2. Objectives

- Understand cloud computing and on-premises infrastructure.
- Differentiate IaaS, PaaS and SaaS.
- Understand public cloud, private cloud and hybrid IT.
- Apply the shared responsibility model.
- Understand scalability, elasticity and cloud pricing.
- Select appropriate Microsoft cloud services for business requirements.
- Develop structured IT support and incident management skills.

## 3. Tools and Resources

| Tool or resource | Purpose |
|---|---|
| Microsoft Azure website | Cloud service discovery |
| Microsoft Learn | Cloud computing learning resources |
| Existing Enterprise IT Lab | On-premises architecture reference |
| Visual Studio Code | Lab documentation |
| PowerShell 7 | Local repository management |
| Notion | Technical reference notes |

No Azure subscription, paid licence or live cloud deployment was required.

## 4. Cloud Service Models

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical infrastructure | Provider | Provider | Provider |
| Virtualisation | Provider | Provider | Provider |
| Guest operating system | Customer | Provider | Provider |
| Application management | Customer | Customer | Provider |
| Data governance | Customer | Customer | Customer |
| User access and permissions | Customer | Customer | Customer |

This is a simplified responsibility matrix. Specific responsibilities depend on the service and configuration.

### Microsoft Service Examples

| Microsoft service | Service model | Purpose |
|---|---|---|
| Azure Virtual Machines | IaaS | Cloud-based virtual servers |
| Azure App Service | PaaS | Managed application hosting |
| Azure SQL Database | PaaS | Managed relational database platform |
| Microsoft 365 | SaaS | Hosted productivity and collaboration services |

## 5. Cloud Deployment Models

| Model | Description |
|---|---|
| Public cloud | Provider-operated infrastructure serving multiple logically isolated customers. |
| Private cloud | Cloud infrastructure dedicated to a single organisation. |
| Hybrid cloud | Integration of private and public cloud environments. |
| Hybrid IT | Integration of traditional on-premises infrastructure with cloud services. |

Traditional on-premises infrastructure is not automatically a private cloud.

Public cloud does not mean that customer data is publicly accessible.

## 6. Practical Exercise 1 — Cloud Service Discovery

### Procedure

1. Open the Microsoft Azure product catalogue.
2. Explore Microsoft cloud service descriptions.
3. Identify the purpose of virtual machines and managed application platforms.
4. Compare the responsibilities associated with IaaS, PaaS and SaaS.
5. Classify relevant Microsoft services by service model.

### Findings

- Azure provides multiple cloud service models.
- Azure Virtual Machines and Azure Virtual Desktop are different services.
- Service classification depends on management responsibilities rather than the number of available features.
- Greater provider management generally reduces customer control over underlying infrastructure.

## 7. Practical Exercise 2 — Business Requirements

### Scenario 1: Legacy Business Application

Requirements:

- Windows Server 2022.
- Administrative access to the guest operating system.
- Custom software installation.
- Firewall configuration.

**Selected solution:** Azure Virtual Machines — IaaS.

The organisation manages the guest operating system, applications, updates and relevant security configurations. Microsoft manages the underlying physical infrastructure and virtualisation.

### Scenario 2: Web Application Hosting

Requirements:

- Deploy a web application.
- Avoid maintaining underlying servers.
- Focus on application development.
- Support changing workload demands.

**Selected solution:** Azure App Service — PaaS.

Microsoft manages the underlying infrastructure and application hosting platform. Developers remain responsible for application code, configuration, access and data.

### Scenario 3: Business Productivity

Requirements:

- Business email.
- Online meetings.
- Document storage and sharing.
- Ready-to-use productivity applications.

**Selected solution:** Microsoft 365 — SaaS.

| Requirement | Microsoft service |
|---|---|
| Email and calendars | Exchange Online |
| Email client | Outlook |
| Meetings and communication | Microsoft Teams |
| Personal work files | OneDrive |
| Shared departmental documents | SharePoint Online |
| Identity management | Microsoft Entra ID |
| Productivity applications | Microsoft 365 Apps |

The organisation remains responsible for user access, licensing, security policies and data governance.

## 8. Practical Exercise 3 — Hybrid IT Architecture

### Business Requirement

Retain existing on-premises Active Directory infrastructure while introducing Microsoft 365 and synchronised cloud identities.

### Proposed Architecture

```mermaid
flowchart TD
    subgraph Local["On-Premises Infrastructure"]
        AD["Active Directory Domain Services"]
        DNS["DNS and DHCP"]
        FS["Local File Servers"]
    end

    AD --> SYNC["Microsoft Entra Connect Sync"]
    SYNC --> ENTRA["Microsoft Entra ID"]
    ENTRA --> M365["Microsoft 365"]
    M365 --> EX["Exchange Online"]
    M365 --> SP["SharePoint Online"]
    M365 --> TEAMS["Microsoft Teams"]
```

### Explanation

Microsoft Entra Connect Sync can synchronise supported identity information from on-premises Active Directory to Microsoft Entra ID.

This allows an organisation to retain its existing infrastructure while introducing cloud-based productivity services.

### Key Findings

- Hybrid IT supports the integration of existing infrastructure with cloud services.
- Sensitive data does not automatically need to remain on-premises.
- Security decisions should consider business requirements, compliance, risk and configuration.

This architecture is conceptual. No identity synchronisation or live hybrid deployment was performed.

## 9. Practical Exercise 4 — IT Support Scenarios

### Ticket 1: Unpatched Azure Virtual Machine

**Issue:** Windows Server has not received security updates for three months.

**Responsible party:** Organisation's IT department.

**Risk:** Exposure to known vulnerabilities and potential security compromise.

**Recommended resolution:**

1. Review Windows Update history.
2. Identify missing security updates.
3. Investigate why updates failed.
4. Assess security and operational risks.
5. Arrange an approved maintenance window.
6. Verify that a recoverable backup exists.
7. Install updates and restart if required.
8. Verify operating system and application functionality.
9. Document the resolution and prevent recurrence.

### Ticket 2: Azure Physical Hardware Failure

**Issue:** Microsoft confirms a physical hardware failure affecting an Azure virtual machine.

**Responsible party:** Microsoft manages the physical infrastructure.

**Recommended resolution:**

1. Review Azure Service Health and Resource Health.
2. Identify affected users and applications.
3. Communicate the incident to stakeholders.
4. Monitor Microsoft's progress.
5. Assess automatic recovery, failover and disaster recovery options.
6. Verify VM and application functionality after recovery.
7. Document and close the incident.

### Ticket 3: Unauthorised SharePoint Document Sharing

**Issue:** An employee accidentally shares a confidential document with an unauthorised external person.

**Responsible party:** Organisation's IT and security teams.

**Recommended resolution:**

1. Immediately revoke unauthorised access.
2. Disable inappropriate sharing links.
3. Preserve the original document and relevant evidence.
4. Review available Microsoft Purview audit logs.
5. Assess whether information was accessed or downloaded.
6. Escalate to security and data protection personnel where appropriate.
7. Review external sharing restrictions.
8. Consider DLP and sensitivity labels where licensing permits.
9. Verify that unauthorised access has been removed.
10. Document the incident.

**Important findings:**

- MFA does not prevent authorised users from accidentally sharing documents.
- Removing external access does not recover previously downloaded copies.
- Deleting the original document is not the appropriate default containment action.

### Ticket 4: Exchange Online Service Outage

**Issue:** Microsoft confirms an Exchange Online outage affecting organisational email services.

**Responsible party:** Microsoft resolves the underlying service outage. The organisation manages its internal incident response.

**Recommended resolution:**

1. Confirm reported symptoms match the known outage.
2. Record the Microsoft Service Health incident reference.
3. Identify affected users and business operations.
4. Notify management and affected employees.
5. Monitor Microsoft's progress.
6. Provide regular incident updates.
7. Consider approved alternative communication methods.
8. Verify email access, sending and receiving after restoration.
9. Document and close the incident.

## 10. Scalability and Elasticity

| Concept | Explanation | Example |
|---|---|---|
| Scalability | Ability to increase or decrease resource capacity. | Increasing VM CPU and RAM. |
| Elasticity | Adjusting resources according to changing demand, often automatically. | Adding application instances during peak traffic and removing them afterwards. |

Elasticity can help maintain application performance while reducing unnecessary resource consumption.

## 11. Cloud Pricing

| Concept | Description |
|---|---|
| CapEx | Investment in long-lived assets, such as physical servers. |
| OpEx | Ongoing operational expenditure. |
| Subscription-based pricing | Recurring payments for service entitlement. |
| Consumption-based pricing | Charges based on measured resource usage. |

Cloud computing is not automatically cheaper than on-premises infrastructure.

Unused licences, provisioned storage, unnecessary resources and data transfer charges can increase operational costs.

## 12. Standard Troubleshooting Workflow

```mermaid
flowchart TD
    A["Establish incident scope"] --> B["Collect errors and evidence"]
    B --> C["Check connectivity and service health"]
    C --> D["Identify responsible party"]
    D --> E["Investigate or escalate"]
    E --> F["Communicate and monitor"]
    F --> G["Verify service restoration"]
    G --> H["Document and close incident"]
```

The workflow should be adapted to the incident. Confirmed provider outages do not necessarily require repeating initial troubleshooting.

## 13. Technical Takeaways

- Select cloud services according to workload requirements and management responsibilities.
- Distinguish traditional on-premises infrastructure from private cloud.
- Match security controls to the specific risk.
- Include escalation, communication and recovery verification in incident procedures.

## 14. Lab Limitations

- No live Azure resources were deployed.
- No paid Azure subscription was activated.
- No production Microsoft 365 tenant was accessed.
- Support tickets were fictional, guided scenarios.
- Recommended administrative actions were discussed rather than executed.
- The hybrid architecture was designed conceptually.
- No additional screenshots were required for this scenario-based lab.

The proposed solutions are conceptual and have not been validated through live deployment or incident remediation.

## 15. Official References

- [Microsoft Learn — Describe cloud computing](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/)
- [Microsoft Learn — Describe cloud service types](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/)
- [Microsoft — Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
- [Azure Virtual Machines](https://azure.microsoft.com/en-gb/products/virtual-machines)
- [Azure App Service](https://azure.microsoft.com/en-gb/products/app-service)
- [Azure SQL Database](https://azure.microsoft.com/en-gb/products/azure-sql/database)
- [Microsoft 365 Documentation](https://learn.microsoft.com/en-us/microsoft-365/)
- [Azure Service Health Documentation](https://learn.microsoft.com/en-us/azure/service-health/overview)

## 16. Conclusion

This document covers cloud service discovery, conceptual architecture planning and illustrative IT support scenarios.

The module established the relationship between cloud service models, deployment approaches, shared security responsibilities and operational troubleshooting.

**Total expenditure:** £0

---

[Previous — Module 01](Module-01-Fundamentals.md) · [Project home](../README.md) · [Next — Module 03](Module-03-Licensing.md)
