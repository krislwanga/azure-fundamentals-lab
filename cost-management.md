# Azure Cost Management

## Overview

This document contains notes and hands-on learning from the Azure Cost Management section of Microsoft Azure Fundamentals (AZ-900).

## Factors Affecting Azure Costs

Azure costs depend on the resources deployed, their configuration, usage, location, and applicable pricing options.

### Resource Types

Different Azure resources have different pricing models.

Examples:

- Virtual Machines
- Storage Accounts
- Databases
- Networking Services

Resource size, performance requirements, and consumption affect pricing.

### Azure Services and Regions

Azure pricing may vary depending on:

- Service type
- Resource configuration
- Azure region
- Pricing model

Organizations should consider cost, performance, and compliance requirements when selecting Azure regions.

### Bandwidth

Bandwidth costs are associated with transferring data.

Ingress:

Data entering Azure.

Egress:

Data leaving Azure.

Inbound data transfers are generally free, while outbound data transfers may incur charges.

### Base Costs and Savings

Organizations can optimize Azure spending through:

- Appropriate resource sizing
- Azure Reservations
- Azure Savings Plans
- Removing unused resources
- Monitoring consumption

### Real-World Example

An organization deploys virtual machines to host internal applications.

The IT department monitors resource utilization and discovers that some virtual machines are oversized.

By selecting smaller VM sizes that still meet performance requirements, the organization can reduce monthly Azure expenses.

### Key Takeaway

Azure costs are influenced by resource types, usage, location, data transfers, and pricing options.

Effective cost management helps organizations optimize spending while maintaining required performance and availability.

## Azure Cost Reduction Methods

Azure provides several pricing options and tools to help organizations reduce and optimize cloud spending.

### Azure Reservations

Azure Reservations provide discounted pricing in exchange for committing to eligible resource usage for a specified period.

Benefits:

- Reduced costs for predictable workloads
- One-year or three-year commitment options
- Improved long-term cost planning

Use Case:

An organization runs a production virtual machine continuously and uses a reservation to reduce costs.

### Azure Spot Virtual Machines

Azure Spot VMs allow organizations to use available Azure computing capacity at discounted rates.

Benefits:

- Significant potential cost savings
- Suitable for temporary workloads
- Useful for batch processing and testing

Important Consideration:

Azure can reclaim Spot VM capacity, causing workloads to be interrupted.

### Azure Hybrid Benefit

Azure Hybrid Benefit allows organizations to use eligible existing Microsoft licenses to reduce Azure costs.

Benefits:

- Reduced licensing expenses
- Better use of existing software investments
- Cost optimization for eligible workloads

### Azure Pricing Calculator

The Azure Pricing Calculator helps organizations estimate the cost of Azure services before deployment.

Estimates may include:

- Virtual Machine costs
- Storage costs
- Networking costs
- Regional pricing differences

### Real-World Example

An organization operates several virtual machines in Azure.

To optimize costs, the IT department:

1. Uses Reservations for predictable production workloads.
2. Uses Spot VMs for interruption-tolerant processing tasks.
3. Applies Azure Hybrid Benefit where eligible.
4. Uses the Pricing Calculator to estimate future expenses.

### Key Takeaway

Reservations = Long-Term Usage Discounts

Spot VMs = Discounted Interruptible Computing

Azure Hybrid Benefit = Existing License Savings

Pricing Calculator = Cost Estimation
