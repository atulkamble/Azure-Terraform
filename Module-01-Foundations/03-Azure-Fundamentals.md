# Module 1.3: Azure Fundamentals for Terraform

## 🎯 Learning Objectives
- Understand Azure hierarchy and organization
- Learn about Azure regions and availability zones
- Master Azure resource naming conventions
- Understand Azure identity and access management
- Learn Azure networking basics

---

## 🏢 Azure Organizational Hierarchy

```
Azure Active Directory (Tenant)
    │
    ├─── Management Group (Optional)
    │       │
    │       ├─── Subscription 1
    │       │       │
    │       │       ├─── Resource Group 1
    │       │       │       │
    │       │       │       ├─── Resource 1
    │       │       │       ├─── Resource 2
    │       │       │       └─── Resource 3
    │       │       │
    │       │       └─── Resource Group 2
    │       │
    │       └─── Subscription 2
    │
    └─── Another Management Group
```

### 1. **Azure Active Directory (AAD / Entra ID)**
- Root of the hierarchy
- Identity and access management
- Single tenant per organization
- Contains users, groups, service principals

### 2. **Management Groups**
- Optional organizational layer
- Group multiple subscriptions
- Apply policies across subscriptions
- Useful for large enterprises

### 3. **Subscriptions**
- Billing boundary
- Access control boundary
- Resource quota limits
- Can have multiple per tenant

**Terraform Example:**
```hcl
data "azurerm_subscription" "current" {}

output "subscription_id" {
  value = data.azurerm_subscription.current.subscription_id
}

output "tenant_id" {
  value = data.azurerm_subscription.current.tenant_id
}
```

### 4. **Resource Groups**
- Logical container for resources
- All resources must be in a resource group
- Resources can only be in one resource group
- Lifecycle management unit

**Terraform Example:**
```hcl
resource "azurerm_resource_group" "example" {
  name     = "my-resource-group"
  location = "East US"
  
  tags = {
    Environment = "Production"
    CostCenter  = "IT"
  }
}
```

### 5. **Resources**
- Individual services (VM, Storage, etc.)
- Deployed within resource groups
- Have unique resource IDs

---

## 🌍 Azure Regions and Geography

### Global Infrastructure

**Azure has 60+ regions worldwide organized by:**
- **Geography** (e.g., United States, Europe, Asia)
- **Region** (e.g., East US, West Europe)
- **Availability Zones** within regions

### Region Naming in Azure

| Display Name | Terraform Name | Location |
|--------------|---------------|----------|
| East US | `eastus` | Virginia |
| East US 2 | `eastus2` | Virginia |
| West US | `westus` | California |
| West US 2 | `westus2` | Washington |
| Central US | `centralus` | Iowa |
| North Europe | `northeurope` | Ireland |
| West Europe | `westeurope` | Netherlands |
| Southeast Asia | `southeastasia` | Singapore |
| UK South | `uksouth` | London |
| Australia East | `australiaeast` | Sydney |

### Get Available Regions

```bash
# List all regions
az account list-locations -o table

# List regions with specific capability
az account list-locations \
  --query "[?metadata.regionType=='Physical'].{Name:name, DisplayName:displayName}" \
  -o table
```

**Terraform Data Source:**
```hcl
data "azurerm_locations" "available" {
  provider = azurerm
}

output "available_locations" {
  value = data.azurerm_locations.available.locations
}
```

### Availability Zones

- Physically separate datacenters within a region
- Each zone has independent power, cooling, networking
- Minimum of 3 zones in enabled regions
- Protects against datacenter failures

**Terraform Example:**
```hcl
resource "azurerm_linux_virtual_machine" "example" {
  name                = "example-vm"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  size                = "Standard_B2s"
  zone                = "1"  # Deploy in Zone 1
  
  # ... other configuration
}
```

### Region Pairs

- Most Azure regions are paired with another region
- Automatic replication for some services
- Updates rolled out sequentially
- Data residency maintained within pair

**Example Pairs:**
- East US ↔ West US
- North Europe ↔ West Europe
- Southeast Asia ↔ East Asia

---

## 📛 Azure Naming Conventions

### Why Naming Conventions Matter
- **Consistency**: Easy to identify resources
- **Organization**: Logical grouping
- **Automation**: Scripting and management
- **Cost Tracking**: Tag-based billing
- **Security**: Access control policies

### Recommended Naming Pattern

```
<resource-type>-<workload>-<environment>-<region>-<instance>
```

**Examples:**
```
rg-webapp-prod-eastus-001        # Resource Group
vnet-webapp-prod-eastus-001      # Virtual Network
vm-webserver-prod-eastus-001     # Virtual Machine
st-webappprodeastus001           # Storage Account (no dashes)
kv-webapp-prod-eastus-001        # Key Vault
```

### Resource Type Abbreviations

| Resource | Abbreviation | Example |
|----------|-------------|---------|
| Resource Group | `rg` | `rg-webapp-prod-eastus` |
| Virtual Network | `vnet` | `vnet-webapp-prod` |
| Subnet | `snet` | `snet-web-prod` |
| Network Security Group | `nsg` | `nsg-web-prod` |
| Virtual Machine | `vm` | `vm-web-prod-001` |
| Storage Account | `st` | `stwebprod001` |
| App Service | `app` | `app-webapp-prod` |
| SQL Database | `sqldb` | `sqldb-webapp-prod` |
| Key Vault | `kv` | `kv-webapp-prod` |
| Public IP | `pip` | `pip-webapp-prod` |
| Load Balancer | `lb` | `lb-webapp-prod` |
| Application Gateway | `agw` | `agw-webapp-prod` |

### Terraform Implementation

```hcl
# variables.tf
variable "project_name" {
  type = string
}

variable "environment" {
  type = string
}

variable "location" {
  type = string
}

variable "instance" {
  type    = string
  default = "001"
}

# locals.tf
locals {
  # Convert location to short name
  location_short = {
    "eastus"      = "eus"
    "eastus2"     = "eus2"
    "westus"      = "wus"
    "westus2"     = "wus2"
    "centralus"   = "cus"
    "northeurope" = "neu"
    "westeurope"  = "weu"
  }
  
  # Base name components
  base_name = "${var.project_name}-${var.environment}-${local.location_short[var.location]}"
  
  # Resource-specific names
  resource_group_name    = "rg-${local.base_name}"
  vnet_name             = "vnet-${local.base_name}"
  storage_account_name  = "st${var.project_name}${var.environment}${local.location_short[var.location]}${var.instance}"
  key_vault_name        = "kv-${local.base_name}-${var.instance}"
}

# main.tf
resource "azurerm_resource_group" "main" {
  name     = local.resource_group_name
  location = var.location
}

resource "azurerm_virtual_network" "main" {
  name                = local.vnet_name
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  address_space       = ["10.0.0.0/16"]
}

resource "azurerm_storage_account" "main" {
  name                     = local.storage_account_name
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

### Naming Restrictions

| Resource | Length | Allowed Characters | Case Sensitive |
|----------|--------|-------------------|----------------|
| Resource Group | 1-90 | Alphanumeric, underscore, parentheses, hyphen, period | No |
| Storage Account | 3-24 | Lowercase letters and numbers | No |
| Virtual Machine | 1-64 (Linux), 1-15 (Windows) | Alphanumeric, hyphen | No |
| Key Vault | 3-24 | Alphanumeric, hyphen | No |
| Virtual Network | 2-64 | Alphanumeric, underscore, hyphen, period | No |

---

## 🏷️ Azure Tags

### What are Tags?
- Key-value pairs
- Metadata for resources
- Used for organization, billing, automation
- Maximum 50 tags per resource

### Common Tag Strategies

**1. Cost Management:**
```hcl
tags = {
  CostCenter  = "IT-001"
  Project     = "WebApp"
  Owner       = "john.doe@company.com"
  BudgetCode  = "12345"
}
```

**2. Environment Management:**
```hcl
tags = {
  Environment = "Production"
  Tier        = "Frontend"
  Version     = "v2.1.0"
}
```

**3. Operations:**
```hcl
tags = {
  ManagedBy    = "Terraform"
  BackupPolicy = "Daily"
  Monitoring   = "Enabled"
  SLA          = "99.9"
}
```

### Terraform Tag Management

```hcl
# Local common tags
locals {
  common_tags = {
    Environment = var.environment
    Project     = var.project_name
    ManagedBy   = "Terraform"
    CostCenter  = var.cost_center
    Owner       = var.owner_email
    CreatedDate = timestamp()
  }
}

# Apply to all resources
resource "azurerm_resource_group" "example" {
  name     = "my-rg"
  location = "East US"
  tags     = local.common_tags
}

# Merge additional tags
resource "azurerm_virtual_machine" "example" {
  # ... configuration
  
  tags = merge(
    local.common_tags,
    {
      Role = "WebServer"
      Tier = "Frontend"
    }
  )
}
```

### Query Resources by Tags

```bash
# Azure CLI
az resource list --tag Environment=Production -o table

az resource list \
  --tag Environment=Production \
  --tag Project=WebApp \
  -o table

# Get cost by tag
az consumption usage list \
  --start-date 2025-11-01 \
  --end-date 2025-11-08 \
  --query "[?tags.Environment=='Production']"
```

---

## 🔐 Azure Identity and Access Management

### Azure Active Directory (Entra ID)

**Key Concepts:**
- **Users**: Individual identities
- **Groups**: Collection of users
- **Service Principals**: Application identities
- **Managed Identities**: Azure resource identities

### Authentication Methods for Terraform

**1. Azure CLI (Development):**
```bash
az login
# Terraform automatically uses these credentials
```

**2. Service Principal (Production):**
```bash
# Create service principal
az ad sp create-for-rbac \
  --name "terraform-sp" \
  --role Contributor \
  --scopes /subscriptions/{subscription-id}

# Output provides:
# - appId (client_id)
# - password (client_secret)
# - tenant (tenant_id)
```

**Terraform Configuration:**
```hcl
provider "azurerm" {
  features {}
  
  subscription_id = var.subscription_id
  client_id       = var.client_id
  client_secret   = var.client_secret
  tenant_id       = var.tenant_id
}
```

**3. Managed Identity (Azure VMs/Services):**
```hcl
provider "azurerm" {
  features {}
  use_msi = true
}
```

### Role-Based Access Control (RBAC)

**Built-in Roles:**
- **Owner**: Full access including access management
- **Contributor**: Full access except access management
- **Reader**: View resources only
- **Specific roles**: Virtual Machine Contributor, Network Contributor, etc.

**Terraform RBAC Assignment:**
```hcl
# Get current user/service principal
data "azurerm_client_config" "current" {}

# Assign role
resource "azurerm_role_assignment" "example" {
  scope                = azurerm_resource_group.example.id
  role_definition_name = "Contributor"
  principal_id         = data.azurerm_client_config.current.object_id
}
```

---

## 🌐 Azure Networking Basics

### Network Topology

```
Azure Subscription
    │
    └─── Resource Group
            │
            ├─── Virtual Network (10.0.0.0/16)
            │       │
            │       ├─── Subnet 1 (10.0.1.0/24) - Web Tier
            │       ├─── Subnet 2 (10.0.2.0/24) - App Tier
            │       └─── Subnet 3 (10.0.3.0/24) - Data Tier
            │
            ├─── Network Security Groups (NSGs)
            │       ├─── NSG-Web (rules for web tier)
            │       ├─── NSG-App (rules for app tier)
            │       └─── NSG-Data (rules for data tier)
            │
            └─── Virtual Machines / Resources
```

### Virtual Network (VNet)

**Terraform Example:**
```hcl
resource "azurerm_virtual_network" "main" {
  name                = "production-vnet"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  
  dns_servers = ["10.0.0.4", "10.0.0.5"]
  
  tags = local.common_tags
}
```

### Subnets

```hcl
resource "azurerm_subnet" "web" {
  name                 = "web-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.1.0/24"]
  
  service_endpoints = ["Microsoft.Storage", "Microsoft.Sql"]
}

resource "azurerm_subnet" "app" {
  name                 = "app-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.2.0/24"]
}

resource "azurerm_subnet" "data" {
  name                 = "data-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.3.0/24"]
}
```

### Network Security Groups (NSGs)

```hcl
resource "azurerm_network_security_group" "web" {
  name                = "nsg-web"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  
  security_rule {
    name                       = "AllowHTTP"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "80"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
  
  security_rule {
    name                       = "AllowHTTPS"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

# Associate NSG with subnet
resource "azurerm_subnet_network_security_group_association" "web" {
  subnet_id                 = azurerm_subnet.web.id
  network_security_group_id = azurerm_network_security_group.web.id
}
```

---

## 📊 Azure Resource ID Format

Every Azure resource has a unique ID:

```
/subscriptions/{subscription-id}/resourceGroups/{resource-group}/providers/{resource-provider}/{resource-type}/{resource-name}
```

**Example:**
```
/subscriptions/12345678-1234-1234-1234-123456789012/resourceGroups/my-rg/providers/Microsoft.Compute/virtualMachines/my-vm
```

**Components:**
- **Subscription ID**: Azure subscription
- **Resource Group**: Container name
- **Provider**: Service provider (Microsoft.Compute, Microsoft.Storage, etc.)
- **Resource Type**: Type of resource
- **Resource Name**: Specific resource name

**Using in Terraform:**
```hcl
output "vm_id" {
  value = azurerm_linux_virtual_machine.example.id
}

# Use ID for dependencies
resource "azurerm_virtual_machine_extension" "example" {
  virtual_machine_id = azurerm_linux_virtual_machine.example.id
  # ...
}
```

---

## 💡 Important Points to Remember

### ✅ Best Practices

1. **Always use consistent naming conventions**
2. **Apply tags to all resources**
3. **Use availability zones for high availability**
4. **Implement proper network segmentation**
5. **Use RBAC with least privilege principle**
6. **Keep resources in same region for performance**
7. **Use resource groups as lifecycle units**
8. **Document your architecture**

### ⚠️ Common Mistakes

1. ❌ Hardcoding subscription/tenant IDs
2. ❌ Using default names
3. ❌ Not applying tags
4. ❌ Mixing environments in same resource group
5. ❌ Not considering region pairs
6. ❌ Ignoring naming restrictions
7. ❌ Over-permissive NSG rules
8. ❌ Not using service endpoints

---

## 🎓 Quiz

1. What are the four levels of Azure hierarchy?
2. What's the difference between a region and an availability zone?
3. Why can't storage account names have uppercase letters?
4. What's the maximum number of tags per resource?
5. What's the difference between Owner and Contributor roles?

### Answers
1. AAD/Tenant → Subscription → Resource Group → Resources
2. Region is a geographic location; availability zones are separate datacenters within a region
3. Storage account names must be globally unique and DNS-compatible
4. 50 tags per resource
5. Owner can manage access; Contributor cannot

---

## 🚀 Practical Exercise

Create a complete naming convention implementation:

```hcl
# Create a module that generates consistent names
# variables.tf
variable "project" { type = string }
variable "environment" { type = string }
variable "location" { type = string }
variable "instance" { type = string default = "001" }

# locals.tf - implement naming logic
# main.tf - create resources with proper names
# outputs.tf - output all resource names
```

---

## ➡️ Next Steps

Continue to [Module 1.4: Setting Up Environment](./04-Environment-Setup.md) where you'll:
- Install and configure all tools
- Set up Azure credentials
- Create your first Terraform project
- Configure remote state

[← Previous: Terraform Basics](./02-Terraform-Basics.md) | [Next: Environment Setup →](./04-Environment-Setup.md)
