# Azure Resource Organization and Naming Convention

## Overview

This project demonstrates Azure resource organization, governance, and lifecycle management using Resource Groups, tagging, RBAC, and Infrastructure as Code principles.

The environment was designed to support multiple application teams while maintaining clear separation between Development and Production workloads.

---

## Naming Convention

A standardized naming convention was adopted to ensure consistency, readability, and scalability across Azure resources.

### Subscription Naming

Format:

sub-<environment>-<application>-<region>

Examples:

* sub-dev-payments-eus
* sub-prd-payments-eus

### Resource Group Naming

Format:

rg-<environment>-<application>-<tier>-<region>

Examples:

* rg-dev-payments-network-eus
* rg-dev-payments-app-eus
* rg-dev-payments-data-eus
* rg-prd-payments-network-eus
* rg-prd-payments-app-eus
* rg-prd-payments-data-eus

### Resource Naming

Format:

<resource-type>-<environment>-<application>-<purpose>-<region>-<instance>

Examples:

* vm-dev-payments-app-eus-01
* vnet-dev-payments-core-eus-01
* sql-prd-payments-main-eus-01

Storage Accounts follow Azure naming restrictions:

* stdevpaymentseus01
* stprdpaymentseus01

---

## Environment Strategy

The Azure environment was organized into separate Resource Groups for Development and Production workloads.

### Development Environment

* rg-dev-payments-network-eus
* rg-dev-payments-app-eus
* rg-dev-payments-data-eus

### Production Environment

* rg-prd-payments-network-eus
* rg-prd-payments-app-eus
* rg-prd-payments-data-eus

This separation improves governance, cost management, access control, and lifecycle management.

---

## Application Tier Organization

Resources were grouped according to functional responsibilities:

### Network Tier

Contains:

* Virtual Networks
* Subnets
* Network Security Groups

Resource Group:

* rg-*-payments-network-eus

### Application Tier

Contains:

* Virtual Machines
* App Services
* Load Balancers

Resource Group:

* rg-*-payments-app-eus

### Data Tier

Contains:

* Storage Accounts
* Azure SQL Databases

Resource Group:

* rg-*-payments-data-eus

---

## Tagging Strategy

The following tags were applied consistently across Resource Groups and resources:

| Tag          | Example Value |
| ------------ | ------------- |
| Environment  | Production    |
| Application  | Payments      |
| Owner        | TeamA         |
| CostCenter   | FIN001        |
| BusinessUnit | Finance       |
| Criticality  | High          |

Purpose:

* Cost allocation
* Resource tracking
* Automation
* Governance reporting

---

## RBAC Strategy

Role-Based Access Control was implemented at the Resource Group level.

### Team Access Model

| Team            | App RG      | Data RG     | Network RG  |
| --------------- | ----------- | ----------- | ----------- |
| TeamA           | Contributor | Reader      | Reader      |
| TeamB           | Reader      | Contributor | Reader      |
| TeamC           | Reader      | Reader      | Contributor |
| Operations Team | Owner       | Owner       | Owner       |

This approach follows the principle of least privilege while enabling collaboration between teams.

---

## Resource Lifecycle Management

Temporary Development Resource Groups can be deleted as a single unit to remove all associated resources.

Example:

* rg-dev-payments-temp-eus

Lifecycle testing included:

* Tag updates
* Resource lock validation
* Bulk deletion
* Verification of Production resource isolation

---

## Infrastructure as Code

Resource Group deployment can be automated using:

* Azure CLI
* ARM Templates
* Bicep
* Terraform

Automation ensures repeatable and consistent deployments across environments.

---

## Repository Structure

/
├── README.md
├── screenshots/
├── terraform/ (optional)
├── bicep/ (optional)
└── documentation/

This repository serves as a demonstration of Azure resource organization, governance, RBAC, tagging, and lifecycle management best practices.
