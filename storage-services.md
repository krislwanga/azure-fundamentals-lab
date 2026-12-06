# Storage Services
Overview
This document contains notes and hands-on learning from the Azure Storage and Database Services section of Microsoft Azure Fundamentals (AZ-900).

## Data Types
### Structured Data
Structured data is organized in a predefined format such as rows and columns.

Example:

- Relational databases
- Azure SQL Database

### Semi-Structured Data
Semi-structured data does not follow a strict schema but contains organizational properties.

Example:

- Azure Table Storage

### Unstructured Data
Unstructured data does not have a predefined format.

Examples:

- Images
- Videos
- Documents
- Executable Files

# Azure Blob Storage
Azure Blob Storage is designed for storing unstructured data.

Examples:

- Images
- Videos
- Documents
- Backups

Storage Tiers:

- Hot Tier
- Cool Tier
- Archive Tier

Use Case:

Store large amounts of file-based data at a low cost.

# Azure Queue Storage
Azure Queue Storage stores small messages for asynchronous processing.

Use Cases:

- Background jobs
- Application workflows
- Delayed processing

Benefit:

Enables applications to communicate and process tasks independently.

# Azure Table Storage
Azure Table Storage is a NoSQL data store designed for semi-structured data.

Benefits:

- Fast access
- Flexible schema
- Large-scale storage

Use Cases:

- Logs
- Sensor data
- Application metadata

# Azure Files
Azure Files provides managed file shares in Azure.

Benefits:

- Accessible through standard file-sharing protocols
- Supports lift-and-shift migrations
- Extends on-premises file shares

Use Cases:

- Shared folders
- Department file storage

# Azure Disk Storage
Azure Disk Storage provides persistent storage for Azure Virtual Machines.

Benefits:

- Managed disks
- SSD and HDD options
- High performance

Use Cases:

- Virtual machine operating systems
- Application storage

# Azure SQL Database
Azure SQL Database is a fully managed relational database service in Azure.

Data Type:

- Structured Data
Benefits:

- Relational database model
- High performance
- Built-in management
- Automatic updates and backups

Use Cases:

- Business applications
- Customer databases
- Inventory systems

Example:

A company stores customer information in rows and columns using Azure SQL Database.

# Azure Cosmos DB
Azure Cosmos DB is a globally distributed NoSQL database service.

Data Type:

- Semi-Structured Data
- NoSQL Data

Benefits:

- Global distribution
- High scalability
- Flexible schema
- Multiple APIs supported

Supported APIs:

- SQL
- MongoDB
- Cassandra
- Gremlin

Use Cases:

- Global web applications
- IoT data
- Large-scale applications

Example:

A worldwide application stores user data in multiple regions while maintaining high availability.

Notes
Documentation in progress.
