# RBAC Summary Report

## Overview

Role-Based Access Control (RBAC) was implemented at the Resource Group level to simulate a multi-team Azure environment. The objective was to enforce the principle of least privilege, ensuring that each team has only the permissions required to perform its responsibilities while maintaining visibility into related resources.

---

## Resource Groups

The following Resource Groups were created:

### Production

* rg-prd-payments-network-eus
* rg-prd-payments-app-eus
* rg-prd-payments-data-eus

### Development

* rg-dev-payments-network-eus
* rg-dev-payments-app-eus
* rg-dev-payments-data-eus

---

## Security Groups

The following Microsoft Entra ID groups were used to represent different operational teams:

| Group Name          | Purpose                            |
| ------------------- | ---------------------------------- |
| TeamA-AppAdmins     | Application administration         |
| TeamB-DBAdmins      | Database administration            |
| TeamC-NetworkAdmins | Network administration             |
| Operations-Team     | Environment governance and support |

---

## RBAC Assignments

### Application Team (TeamA-AppAdmins)

| Resource Group              | Role        |
| --------------------------- | ----------- |
| rg-prd-payments-app-eus     | Contributor |
| rg-prd-payments-data-eus    | Reader      |
| rg-prd-payments-network-eus | Reader      |

#### Rationale

The Application Team is responsible for deploying and managing application resources such as Virtual Machines and App Services. Contributor access allows them to create, modify, and delete application resources. Reader access to the Data and Network Resource Groups enables visibility into supporting infrastructure without allowing unauthorized changes.

---

### Database Team (TeamB-DBAdmins)

| Resource Group              | Role        |
| --------------------------- | ----------- |
| rg-prd-payments-data-eus    | Contributor |
| rg-prd-payments-app-eus     | Reader      |
| rg-prd-payments-network-eus | Reader      |

#### Rationale

The Database Team manages Azure SQL Databases and Storage Accounts. Contributor permissions are granted only within the Data Resource Group. Reader access elsewhere provides visibility for troubleshooting and dependency analysis while protecting application and network configurations.

---

### Network Team (TeamC-NetworkAdmins)

| Resource Group              | Role        |
| --------------------------- | ----------- |
| rg-prd-payments-network-eus | Contributor |
| rg-prd-payments-app-eus     | Reader      |
| rg-prd-payments-data-eus    | Reader      |

#### Rationale

The Network Team is responsible for Virtual Networks, Subnets, Network Security Groups, and Load Balancers. Contributor access is limited to the Network Resource Group. Reader permissions on other Resource Groups support operational awareness without granting unnecessary administrative privileges.

---

### Operations Team

| Resource Group      | Role  |
| ------------------- | ----- |
| All Resource Groups | Owner |

#### Rationale

The Operations Team is responsible for platform governance, resource lifecycle management, and access administration. The Owner role allows them to manage resources and assign RBAC permissions when required.

---

## Access Model Summary

| Team                | App RG      | Data RG     | Network RG  |
| ------------------- | ----------- | ----------- | ----------- |
| TeamA-AppAdmins     | Contributor | Reader      | Reader      |
| TeamB-DBAdmins      | Reader      | Contributor | Reader      |
| TeamC-NetworkAdmins | Reader      | Reader      | Contributor |
| Operations-Team     | Owner       | Owner       | Owner       |

---

## Security Principles Applied

### Principle of Least Privilege

Users and groups were granted only the minimum permissions required to perform their duties.

### Separation of Duties

Administrative responsibilities were distributed across dedicated teams to reduce operational risk.

### Resource Isolation

Application, Database, and Network resources were separated into different Resource Groups, allowing permissions to be assigned independently.

### Governance and Auditability

RBAC assignments provide clear accountability and simplify auditing by linking permissions directly to team responsibilities.

---

## Outcome

The RBAC implementation successfully simulated a real-world enterprise Azure environment by:

* Restricting administrative access to authorized teams.
* Protecting critical resources from accidental modification.
* Supporting collaboration through read-only visibility.
* Enforcing governance through role-based permissions.
* Demonstrating Azure best practices for access management.
