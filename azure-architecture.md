# Azure Architecture

### Overview
This document contains notes and hands-on learning from the Azure Architecture and Core Services section of Microsoft Azure Fundamentals (AZ-900).

### Azure Geographies
Azure geographies are groups of regions that typically preserve data residency and compliance requirements.

Examples:

- United States
- Europe
- Asia Pacific

### Azure Regions
An Azure region is a collection of datacenters deployed within a specific geographic area.

Examples:

- East US
- West US
- Central US

### Benefits:

- Reduced latency
- Data residency options
- Disaster recovery support

### Availability Zones
Availability Zones are physically separate datacenters within the same Azure region.

Benefits:

- Increased resiliency
- High availability
- Protection against datacenter failures

Example:

A virtual machine can be deployed across multiple availability zones to reduce the impact of outages.

### Azure Resources
A resource is any manageable item available within Azure.

Examples:

- Virtual Machines
- Storage Accounts
- Virtual Networks
- Databases

### Resource Groups
A Resource Group is a logical container used to organize and manage Azure resources.

Benefits:

- Simplified management
- Easier access control
- Resource organization
- Cost tracking

Example:

A company may place all resources related to a web application into a single Resource Group.

## Azure Marketplace
Azure Marketplace is an online catalog of applications, services, and solutions that can be deployed into Azure.

Benefits:

- Simplified deployment
- Pre-configured solutions
- Third-party vendor offerings
- Reduced implementation time

Examples:

- Virtual Machines
- Security Appliances
- Firewalls
- Databases
- Monitoring Solutions

Use Case:

Organizations can search for solutions in Azure Marketplace, configure settings, and deploy resources directly into their Azure environment.

# Azure Management Tools

## Azure Portal
Azure Portal is a web-based interface for managing Azure resources.

Benefits:

- Graphical interface
- Self-service management
- Resource monitoring
- Resource deployment

## Azure CLI
Azure CLI is a command-line tool for managing Azure resources.

Benefits:

- Automation
- Scripting
- Repeatable deployments

## Azure PowerShell
Azure PowerShell provides Azure management capabilities through PowerShell commands.

Benefits:

- PowerShell integration
- Automation
- Administrative management

## Azure Cloud Shell
Azure Cloud Shell is a browser-based command-line environment.

Benefits:

- No installation required
- Supports Azure CLI
- Supports Azure PowerShell
- Accessible from Azure Portal

Key Takeaway

Azure Portal = Graphical Management

Azure CLI = Command-Line Management

Azure PowerShell = PowerShell Management

Cloud Shell = Browser-Based Management

## Azure Advisor
Azure Advisor is a personalized recommendation service that helps organizations optimize Azure environments.

Azure Advisor analyzes deployed resources and provides actionable recommendations.

### Recommendation Categories

### Cost
Identifies opportunities to reduce Azure spending.

### Security
Provides suggestions to improve security posture.

### Reliability
Recommends improvements to increase availability and resiliency.

### Performance
Identifies opportunities to improve resource performance.

### Operational Excellence
Provides recommendations to improve resource management and operational efficiency.

Key Takeaway

Azure Advisor acts as a built-in Azure consultant that helps optimize cost, security, reliability, performance, and operational excellence.

# Azure Architecture Diagram

<img width="773" height="1512" alt="azure-architecture-diagram" src="https://github.com/user-attachments/assets/54b1d12f-838e-4992-b2a5-5d403887a5e4" />

