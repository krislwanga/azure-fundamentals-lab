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
