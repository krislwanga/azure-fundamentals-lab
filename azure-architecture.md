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

## Microsoft Cloud Adoption Framework for Azure

The Microsoft Cloud Adoption Framework (CAF) provides guidance, tools, best practices, and documentation to help organizations successfully adopt cloud computing.

CAF helps organizations align cloud adoption with business objectives while addressing technical, operational, security, and governance requirements.

### Cloud Adoption Framework Stages

#### Strategy
Identify business motivations and objectives for cloud adoption.

#### Plan
Develop a cloud adoption plan, including workloads, timelines, and priorities.

#### Ready
Prepare the Azure environment for cloud deployment and migration.

#### Adopt
Migrate existing workloads or develop new cloud solutions.

#### Govern
Establish policies, compliance requirements, and security standards.

#### Manage
Monitor, maintain, and optimize cloud resources.

#### Organize
Define responsibilities, teams, and ownership throughout the cloud adoption process.

### Real-World Example

An organization plans to migrate its on-premises file server to Microsoft Azure.

Using CAF, the organization develops a migration strategy, prepares the Azure environment, migrates resources, establishes security policies, and implements ongoing monitoring and management.

### Key Takeaway

The Cloud Adoption Framework provides a structured roadmap for successful Azure adoption.

Strategy → Plan → Ready → Adopt

Supported by:

Govern + Manage + Organize

## Azure Service Level Agreements (SLAs)

A Service Level Agreement (SLA) is a formal commitment from Microsoft regarding the availability and performance of an Azure service.

SLAs are commonly expressed as percentages representing service availability.

### Common SLA Percentages

| SLA | Approximate Monthly Downtime (30 Days) |
|-----|----------------------------------------|
| 99% | 7 hours, 12 minutes |
| 99.9% | 43 minutes, 12 seconds |
| 99.95% | 21 minutes, 36 seconds |
| 99.99% | 4 minutes, 19 seconds |
| 99.999% | 26 seconds |

These figures represent approximate downtime corresponding to each availability percentage.

### Composite SLA

A Composite SLA represents the combined availability of multiple dependent services.

When an application requires multiple services to function, its overall availability may be lower than the availability of each individual service.

### Composite SLA Example

Service A Availability: 99.9%

Service B Availability: 99.9%

Composite SLA:

0.999 × 0.999 = 0.998001

Combined Availability: 99.8001%

This calculation assumes both services must be available and their failures are independent.

### Improving Availability

Organizations can improve application availability through:

- Redundant resources
- Availability Zones
- Multiple application instances
- Load balancing
- Disaster recovery planning

### Real-World Example

An organization hosts a business application using multiple Azure services.

The IT team reviews individual service SLAs and calculates the composite availability to determine whether the architecture meets business requirements.

### Key Takeaway

SLA = Service Availability Commitment

Composite SLA = Combined Availability of Dependent Services

Higher Availability Requirements = Greater Need for Resilient Architecture

## Azure Service Lifecycle

Azure services and features progress through different lifecycle stages before becoming generally available.

### Private Preview

A service or feature is made available to a limited group of customers for testing and feedback.

Characteristics:

- Limited availability
- Early testing
- Feedback collection
- Features may change

### Public Preview

A service or feature becomes available to a broader audience for evaluation.

Characteristics:

- Wider availability
- Continued testing and feedback
- Features may change before final release
- Support and SLA limitations may apply

### General Availability (GA)

A service or feature is officially released and considered ready for production use.

Characteristics:

- Production-ready release
- Standard support arrangements generally apply
- Applicable SLAs may be available
- Broader customer adoption

### Real-World Example

An organization evaluates a new Azure security feature during Public Preview.

The IT department tests the feature in a nonproduction environment before considering production deployment after General Availability.

### Key Takeaway

Private Preview = Limited Testing

Public Preview = Broader Evaluation

General Availability = Production-Ready Release

<img width="773" height="1512" alt="azure-architecture-diagram" src="https://github.com/user-attachments/assets/54b1d12f-838e-4992-b2a5-5d403887a5e4" />

