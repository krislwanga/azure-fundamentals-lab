# Cloud Concepts

Overview

This document contains notes and hands-on learning from the Cloud Concepts section of Microsoft Azure Fundamentals (AZ-900).

## Topics Covered

- Cloud Computing
- Public Cloud
- Private Cloud
- Hybrid Cloud
- Consumption-Based Model
- Benefits of Cloud Computing

## Notes

### What is Cloud Computing?

Cloud computing is the delivery of computing services such as servers, storage, databases, networking, software, and analytics over the Internet.

### Scalability

Scalability is the ability to increase or decrease resources to meet demand.

Example: A company can add more virtual machines when application usage increases.

### Elasticity

Elasticity is the automatic scaling of resources based on real-time demand.

Example: A web application automatically adds resources during high traffic periods and removes them when traffic decreases.

### Agility

Agility is the ability to deploy and configure resources quickly.

Example: A virtual machine can be created in minutes instead of waiting weeks for physical hardware.

### Fault Tolerance

Fault tolerance is the ability of a system to continue operating even when a component fails.

Example: If one server fails, another server continues providing the service.

### Disaster Recovery

Disaster recovery is the ability to recover systems and data after a major outage or disaster.

Example: A backup environment can be used if an entire datacenter becomes unavailable.

### High Availability

High availability is the ability of a service to remain available with minimal downtime.

Example: Applications can be deployed across multiple regions or availability zones to reduce service interruptions

# Economies of Scale

Economies of scale refer to the cost advantages gained when organizations purchase resources in large quantities.

Large cloud providers can purchase:

- Hardware
- Datacenter Infrastructure
- Network Bandwidth
- Power and Cooling Services

at significantly lower costs than individual organizations.

These savings allow cloud providers to offer computing services at competitive prices while reducing infrastructure costs for customers.

Example:

A cloud provider may operate hundreds of thousands of servers across multiple datacenters. Because resources are purchased in bulk, the cost per unit is significantly lower than that of a small organization managing its own infrastructure.

# Capital Expenditure (CapEx)
Capital Expenditure (CapEx) is the upfront cost of purchasing and owning physical infrastructure.

Examples:

- Servers
- Networking Equipment
- Datacenter Hardware
- Storage Systems
  
Characteristics:

- High initial investment
- Organization owns the infrastructure
- Costs decrease over time after purchase
- Organization is responsible for maintenance

# Operational Expenditure (OpEx)

Operational Expenditure (OpEx) is the ongoing cost of operating services.

Examples:

- Monthly cloud subscriptions
- Pay-as-you-go cloud services

Characteristics:

- No large upfront investment
- Pay only for resources used
- Maintenance is handled by the cloud provider
- Easier to scale resources as needed

Consumption-Based Model

The consumption-based model allows customers to pay only for the resources they consume.

Key Benefits:

- No upfront costs
- Flexible pricing
- Supports scalability
- Supports elasticity
- Helps organizations manage costs more efficiently

Example:

A virtual machine can be deployed when needed and deallocated when it is no longer required, reducing unnecessary costs.

# Infrastructure as a Service (IaaS)

Infrastructure as a Service (IaaS) provides virtualized computing resources over the Internet.

## Customer Responsibilities:

- Operating System
- Applications
- Data
- Runtime
- Security Configuration

## Cloud Provider Responsibilities:

- Physical Servers
- Networking
- Storage
- Datacenter Infrastructure

Example:

Azure Virtual Machines

# Platform as a Service (PaaS)

Platform as a Service (PaaS) provides a platform for developing and deploying applications without managing the underlying infrastructure.

## Customer Responsibilities:

- Applications
- Data

## Cloud Provider Responsibilities:

- Operating System
- Runtime
- Middleware
- Servers
- Networking
- Storage

Example:

Azure App Service

# Software as a Service (SaaS)

Software as a Service (SaaS) provides fully managed applications over the Internet.

## Customer Responsibilities:

- Data
- User Access

## Cloud Provider Responsibilities:

- Application
- Runtime
- Operating System
- Servers
- Networking
- Datacenter

Example:

Microsoft 365

# Cloud Deployment Models Diagram

<img width="871" height="416" alt="cloud-concepts-diagram" src="https://github.com/user-attachments/assets/5862461e-8e51-467a-8071-e6fef85b68a4" />
