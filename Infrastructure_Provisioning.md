# Infrastructure Provisioning

## Overview

The Azure environment was provisioned using Azure CLI commands and Infrastructure as Code (IaC) templates. The deployment created Resource Groups for Development and Production environments, applied tags, and established the foundation for resource deployment and RBAC configuration.

---

# Azure CLI Commands

## Login to Azure

```bash
az login
```

## Create Development Resource Groups

```bash
az group create \
  --name rg-dev-payments-network-eus \
  --location eastus

az group create \
  --name rg-dev-payments-app-eus \
  --location eastus

az group create \
  --name rg-dev-payments-data-eus \
  --location eastus
```

## Create Production Resource Groups

```bash
az group create \
  --name rg-prd-payments-network-eus \
  --location eastus

az group create \
  --name rg-prd-payments-app-eus \
  --location eastus

az group create \
  --name rg-prd-payments-data-eus \
  --location eastus
```

---

## Apply Tags to Resource Groups

```bash
az group update \
  --name rg-prd-payments-app-eus \
  --set tags.Environment=Production \
         tags.Application=Payments \
         tags.Owner=TeamA \
         tags.CostCenter=FIN001
```

---

## Assign RBAC Permissions

### Application Team

```bash
az role assignment create \
  --assignee TeamA-AppAdmins \
  --role Contributor \
  --resource-group rg-prd-payments-app-eus
```

### Database Team

```bash
az role assignment create \
  --assignee TeamB-DBAdmins \
  --role Contributor \
  --resource-group rg-prd-payments-data-eus
```

### Network Team

```bash
az role assignment create \
  --assignee TeamC-NetworkAdmins \
  --role Contributor \
  --resource-group rg-prd-payments-network-eus
```

### Operations Team

```bash
az role assignment create \
  --assignee Operations-Team \
  --role Owner \
  --resource-group rg-prd-payments-app-eus
```

---

## Delete Temporary Development Resource Group

```bash
az group delete \
  --name rg-dev-payments-temp-eus \
  --yes \
  --no-wait
```

---

# Bicep Template Example

File: `resourcegroups.bicep`

```bicep
targetScope = 'subscription'

resource devNetworkRG 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'rg-dev-payments-network-eus'
  location: 'eastus'
}

resource devAppRG 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'rg-dev-payments-app-eus'
  location: 'eastus'
}

resource devDataRG 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'rg-dev-payments-data-eus'
  location: 'eastus'
}

resource prodNetworkRG 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'rg-prd-payments-network-eus'
  location: 'eastus'
}

resource prodAppRG 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'rg-prd-payments-app-eus'
  location: 'eastus'
}

resource prodDataRG 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: 'rg-prd-payments-data-eus'
  location: 'eastus'
}
```

### Deploy the Bicep Template

```bash
az deployment sub create \
  --location eastus \
  --template-file resourcegroups.bicep
```

---

# Terraform Example

File: `main.tf`

```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "dev_app" {
  name     = "rg-dev-payments-app-eus"
  location = "East US"

  tags = {
    Environment = "Development"
    Application = "Payments"
    Owner       = "TeamA"
  }
}

resource "azurerm_resource_group" "prod_app" {
  name     = "rg-prd-payments-app-eus"
  location = "East US"

  tags = {
    Environment = "Production"
    Application = "Payments"
    Owner       = "TeamA"
  }
}
```

### Deploy with Terraform

```bash
terraform init
terraform plan
terraform apply
```

---

# Repository Structure

```text
azure-resource-governance-lab/
│
├── README.md
├── RBAC_Report.md
├── Infrastructure_Provisioning.md
│
├── bicep/
│   └── resourcegroups.bicep
│
├── terraform/
│   └── main.tf
│
└── screenshots/
    ├── resource-groups.png
    ├── tags.png
    ├── rbac-assignments.png
    └── deployed-resources.png
```

## Outcome

The infrastructure was successfully provisioned using repeatable deployment methods. Azure CLI commands were used for manual provisioning and validation, while Bicep and Terraform templates demonstrated Infrastructure as Code practices for automated and consistent deployments.
