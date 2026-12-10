# Identity Services
Overview
This document contains notes and hands-on learning from the Identity Services section of Microsoft Azure Fundamentals (AZ-900).

## Authentication
Authentication is the process of verifying a user's identity.

Examples:

- Passwords
- Multi-Factor Authentication (MFA)
- Fingerprints
- Face Recognition

Key Takeaway:

Authentication answers the question:

Who are you?

## Authorization
Authorization determines what resources and actions a user is permitted to access.

Examples:

- File Access
- Application Access
- Administrative Roles

Key Takeaway:

Authorization answers the question:

What are you allowed to do?

## Microsoft Entra ID (Azure Active Directory)
Microsoft Entra ID is a cloud-based identity and access management service.

Capabilities:

- User Management
- Group Management
- Authentication
- Authorization
- Single Sign-On (SSO)
- Multi-Factor Authentication (MFA)

Use Case:

Organizations use Microsoft Entra ID to manage user identities and control access to resources and applications.

## Key Takeaway
Authentication = Verify Identity

Authorization = Determine Access

Microsoft Entra ID = Manage Identities and Access

## Azure Role-Based Access Control (RBAC)

Azure Role-Based Access Control (RBAC) is an authorization system that manages access to Azure resources.

RBAC allows administrators to assign specific permissions to users, groups, and application identities.

### Key Components

1. Security Principal - Who receives access.
2. Role Definition - What permissions are granted.
3. Scope - Where permissions apply.

### Common Built-in Roles

- Owner: Full resource management and access assignment permissions.
- Contributor: Can manage resources but cannot assign Azure RBAC roles.
- Reader: Can view resources but cannot modify them.

### RBAC Scope Hierarchy

1. Management Group
2. Subscription
3. Resource Group
4. Individual Resource

### Principle of Least Privilege

Least privilege means granting only the permissions necessary to perform assigned responsibilities.

### Real-World Example

An IT Support Technician receives the Virtual Machine Contributor role for a specific resource group.

The technician can manage virtual machines within that scope without receiving unnecessary administrative permissions across the entire Azure subscription.

### Key Takeaway

Azure RBAC = Who + Role + Scope

RBAC helps organizations manage access securely by assigning appropriate permissions to identities at specific resource scopes.
