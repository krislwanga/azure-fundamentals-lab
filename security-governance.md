# Security and Governance
Overview
This document contains notes and hands-on learning from the Security and Governance section of Microsoft Azure Fundamentals (AZ-900).

## Microsoft Defender for Cloud (Azure Security Center)
Microsoft Defender for Cloud is a centralized security management service that continuously assesses Azure resources and provides security recommendations.

Capabilities:

- Security monitoring
- Vulnerability assessment
- Threat detection
- Security recommendations

Benefits:

- Improved security posture
- Centralized visibility
- Threat protection
- Security best practices

Recommendation Examples

- Enable Multi-Factor Authentication (MFA)
- Restrict exposed ports
- Enable endpoint protection
- Improve configuration security

Service Tiers

- Free Tier
- Provides security recommendations and basic security assessment.

Microsoft Defender Plans

Provides advanced threat protection and enhanced security monitoring.

Key Takeaway

Microsoft Defender for Cloud helps organizations continuously assess, monitor, and improve the security of Azure resources.

## Azure Key Vault

Azure Key Vault is a managed Azure service designed to securely store and manage sensitive information.

### Key Capabilities

- Centralized management of secrets, keys, and certificates
- Secure access through authentication and authorization
- Integration with Azure services
- Access monitoring and logging
- Protection of sensitive application information

### Secrets

Secrets include sensitive information such as:

- Database passwords
- API keys
- Application credentials

### Cryptographic Keys

Cryptographic keys are used to protect information through encryption and other cryptographic operations.

### Certificates

Certificates help establish digital trust and secure communications between applications and services.

### Real-World Use Case

An organization stores database credentials in Azure Key Vault instead of embedding them directly into application code.

Applications can securely retrieve authorized secrets using managed identities.

### Key Takeaway

Azure Key Vault = Secure Storage for Secrets, Keys, and Certificates.

Azure Key Vault supports least privilege, centralized security management, and secure application development.

## Azure Resource Locks

Azure Resource Locks help prevent accidental deletion or modification of important Azure resources.

Resource locks provide an additional layer of protection beyond Role-Based Access Control (RBAC).

### Types of Resource Locks

#### CanNotDelete

- Prevents deletion of protected resources.
- Authorized users can still modify resources.
- Helps protect critical infrastructure from accidental removal.

#### ReadOnly

- Prevents modification and deletion through Azure Resource Manager.
- Allows read operations.
- Restricts management operations even when users have elevated RBAC permissions.

### Resource Lock Scopes

Resource locks can be applied at:

- Subscription level
- Resource Group level
- Individual Resource level

Locks applied at higher scopes are inherited by resources beneath them.

### Real-World Example

An organization applies a CanNotDelete lock to a production resource group containing critical infrastructure.

Even administrators with Owner permissions cannot delete the protected resources until the lock is removed by an authorized user.

### Key Takeaway

RBAC determines what actions users are authorized to perform.

Resource Locks protect resources against accidental deletion or modification.

Together, they help organizations maintain secure and reliable Azure environments.

## Azure Resource Tags

Azure Resource Tags are name-value pairs used to organize, identify, and manage Azure resources.

Tags provide additional information about resources and help organizations manage their Azure environments.

### Common Tagging Strategies

- Department
- Environment
- Project
- Owner
- Cost Center

### Example Resource Tags

| Tag Name | Value |
|----------|-------|
| Department | IT |
| Environment | Production |
| Owner | IT-Team |
| Project | Website |
| CostCenter | 1001 |

### Benefits

- Improved resource organization
- Easier resource identification
- Cost tracking and reporting
- Simplified resource management
- Support for governance standards

### Important Considerations

- Tags consist of name-value pairs.
- Tags are not automatically inherited by resources.
- Azure Policy can help enforce tagging requirements.
- Tags do not provide access control or security protection.

### Real-World Example

An organization assigns Department and CostCenter tags to Azure resources.

Administrators can use these tags to identify resource ownership and analyze cloud spending across departments.

### Key Takeaway

Azure Resource Tags = Organization + Identification + Cost Tracking.
