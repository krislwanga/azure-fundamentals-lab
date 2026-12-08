# Networking Services
Overview
This document contains notes and hands-on learning from the Azure Networking Services section of Microsoft Azure Fundamentals (AZ-900).

### Virtual Network (VNet)
A Virtual Network (VNet) is a private network in Azure that allows Azure resources to communicate securely.

Benefits:

- Resource isolation
- Secure communication
- Cloud-based networking
  
# VPN Gateway
A VPN Gateway creates a secure connection between Azure and external networks.

Use Cases:

- Connect on-premises networks to Azure
- Connect remote users to Azure resources
  
# Content Delivery Network (CDN)
A Content Delivery Network distributes content closer to users around the world.

Benefits:

- Reduced latency
- Faster content delivery
- Improved user experience

# Load Balancer
Azure Load Balancer distributes traffic across multiple resources.

Benefits:

- High availability
- Improved performance
- Traffic distribution

# Application Gateway
Application Gateway is a web traffic load balancer for HTTP and HTTPS applications.

Benefits:

- Web traffic management
- High availability
- Secure application delivery

# Network Security Groups (NSGs)
Network Security Groups allow administrators to control inbound and outbound traffic for Azure resources.

Benefits:

- Traffic filtering
- Security enforcement
- Access control

Examples:

- Allow web traffic (Port 80)
- Allow HTTPS traffic (Port 443)
- Block Remote Desktop access (Port 3389)

Key Takeaway:

Network Security Groups act as traffic filtering rules for Azure resources.

# Application Security Groups (ASGs)
Application Security Groups provide logical groupings of Azure resources.

Benefits:

- Simplified rule management
- Easier administration
- Improved organization

Example:

Multiple web servers can be grouped into a single Application Security Group and managed together.

Key Takeaway:

Application Security Groups organize resources, while Network Security Groups control traffic.

# User-Defined Routes (UDRs)
Azure automatically creates system routes that control traffic flow within Virtual Networks.

User-Defined Routes allow administrators to customize or override Azure's default routing behavior.

Benefits:

- Custom traffic paths
- Security enforcement
- Traffic inspection
-Enhanced network control

Use Cases:

- Route traffic through Azure Firewall
- Route traffic through security appliances
- Implement custom network architectures

Key Takeaway:

User-Defined Routes allow administrators to override default Azure routes and control how network traffic flows within a Virtual Network.

# Azure Firewall
Azure Firewall is a managed, cloud-based firewall service that provides centralized network security for Azure resources.

Benefits:

- Built-in high availability
- Automatic scalability
- Centralized traffic filtering
- Security monitoring

Use Cases:

- Control inbound traffic
- Control outbound traffic
- Protect Azure workloads
- Enforce security policies

## Fully Qualified Domain Name (FQDN) Support
Azure Firewall can create filtering rules based on domain names.

Examples:

- microsoft.com
- github.com
- learn.microsoft.com

Key Takeaway:

Azure Firewall provides centralized security and traffic filtering for Azure environments.

# Azure DDoS Protection
Azure DDoS Protection helps protect Azure resources against Distributed Denial of Service (DDoS) attacks.

A DDoS attack occurs when large volumes of malicious traffic attempt to overwhelm a service and prevent access by legitimate users.

Benefits:

- Automatic attack detection
- Traffic mitigation
- Service availability protection
- Cost protection during attacks

Protection Tiers

Basic

- Included automatically with Azure resources.
- Provides baseline DDoS protection.

Standard

- Provides enhanced protection and monitoring for Azure Virtual Networks.

Benefits include:

- Attack analytics
- Attack alerts
- Advanced mitigation

Key Takeaway:

Azure DDoS Protection helps maintain service availability by detecting and mitigating malicious traffic before it impacts Azure resources.

### Notes

Documentation in progress.
