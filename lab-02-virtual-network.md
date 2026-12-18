# Lab 02: Azure Virtual Networks and Subnets

## Lab Overview

This lab demonstrates the creation and configuration of an Azure Virtual Network (VNet) with two custom subnets using the Microsoft Azure Portal.

The purpose of this exercise is to apply networking fundamentals, including IPv4 addressing, subnetting, and network organization, within a cloud environment.

## Lab Objectives

- Create an Azure Virtual Network.
- Configure a private IPv4 address space.
- Create multiple non-overlapping subnets.
- Understand Azure IP address reservations.
- Explore Azure networking security settings.
- Verify successful deployment.

## Azure Environment

| Setting | Configuration |
|---------|---------------|
| Cloud Platform | Microsoft Azure |
| Subscription | Azure subscription 1 |
| Resource Group | AZ900-Lab-RG |
| Region | East US |
| Virtual Network | AZ900-Lab-VNet |
| Address Space | 10.0.0.0/16 |
| Deployment Method | Azure Portal |

## Subnet Configuration

| Subnet | Address Range | Total IPs | Available Azure IPs |
|--------|---------------|-----------|---------------------|
| Staff-Subnet | 10.0.1.0/24 | 256 | 251 |
| Servers-Subnet | 10.0.2.0/24 | 256 | 251 |

Both subnets exist within the larger 10.0.0.0/16 VNet address space.

Azure reserves five IP addresses within each subnet.

## Implementation Steps

1. Signed into the Microsoft Azure Portal.
2. Navigated to Virtual Networks.
3. Selected Create Virtual Network.
4. Selected the existing AZ900-Lab-RG resource group.
5. Named the virtual network AZ900-Lab-VNet.
6. Selected East US as the deployment region.
7. Left optional paid networking security services disabled.
8. Configured the VNet address space as 10.0.0.0/16.
9. Removed the automatically generated default subnet.
10. Created Staff-Subnet using 10.0.1.0/24.
11. Created Servers-Subnet using 10.0.2.0/24.
12. Enabled private subnet settings for both subnets.
13. Reviewed and validated the configuration.
14. Successfully deployed the virtual network.
15. Verified both subnets in the Azure Portal.

## Security Considerations

- Both subnets were configured without default outbound Internet access.
- Azure Firewall and Azure Bastion were not enabled.
- No NAT Gateway was deployed.
- No Network Security Groups (NSGs) were assigned during this lab.
- Separate subnets provide logical network organization but do not automatically prevent communication between them.

Future labs will explore NSGs and traffic filtering.

## Lab Verification

The Azure Virtual Network was successfully deployed.

Both custom subnets were verified in the Azure Portal:

- Staff-Subnet: 10.0.1.0/24
- Servers-Subnet: 10.0.2.0/24

Each subnet displayed 251 available IP addresses.

## Screenshot Evidence

Screenshot will be added after uploading azure-vnet-subnets-lab.png.

## Skills Demonstrated

- Azure Virtual Network Creation
- IPv4 Address Planning
- CIDR and Subnetting
- Azure Subnet Configuration
- Cloud Network Organization
- Azure Portal Navigation
- Basic Network Security Planning
- Technical Documentation

## Lessons Learned

This lab reinforced my understanding of how traditional networking concepts apply to Microsoft Azure.

I learned how a larger VNet address space can be divided into smaller, non-overlapping subnets.

I also learned that Azure reserves five IP addresses per subnet and that separate subnets do not automatically provide traffic isolation.

## Future Improvements

- Configure Network Security Groups.
- Create inbound and outbound security rules.
- Explore inter-subnet communication.
- Deploy test virtual machines when appropriate.
- Document Azure network traffic controls.

## Lab Status

Completed - VNet and subnet configuration verified.
