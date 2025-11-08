# Module 9.1: Common Interview Questions - Azure Terraform

## 📋 Table of Contents
1. [Basic Level Questions](#basic-level-questions)
2. [Intermediate Level Questions](#intermediate-level-questions)
3. [Advanced Level Questions](#advanced-level-questions)
4. [Behavioral Questions](#behavioral-questions)

---

## 🎯 Basic Level Questions

### Q1: What is Terraform and why use it over Azure Portal?

**Answer:**
Terraform is an Infrastructure as Code (IaC) tool that allows you to define, provision, and manage infrastructure using declarative configuration files.

**Advantages over Azure Portal:**
- **Automation**: No manual clicking
- **Version Control**: Track all changes via Git
- **Reproducibility**: Same code = same infrastructure
- **Documentation**: Code serves as documentation
- **Collaboration**: Multiple team members can work together
- **Multi-cloud**: Works across AWS, Azure, GCP
- **State Management**: Tracks infrastructure state
- **Testing**: Can test infrastructure changes

**Example:**
```hcl
# 5 lines of code vs 10+ portal clicks
resource "azurerm_resource_group" "example" {
  name     = "production-rg"
  location = "East US"
  tags     = { Environment = "Production" }
}
```

---

### Q2: Explain the Terraform workflow (init, plan, apply, destroy).

**Answer:**

```
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│  INIT   │──▶│  PLAN   │──▶│  APPLY  │──▶│ DESTROY │
└─────────┘   └─────────┘   └─────────┘   └─────────┘
```

**1. terraform init**
- Downloads provider plugins (azurerm, aws, etc.)
- Initializes backend (local or remote state)
- Downloads modules
- Prepares working directory

**2. terraform plan**
- Reads configuration files (.tf)
- Compares desired state with current state
- Shows what will change (+, -, ~)
- No changes made yet (dry-run)

**3. terraform apply**
- Executes the plan
- Creates/updates/deletes resources
- Updates state file
- Asks for confirmation (unless -auto-approve)

**4. terraform destroy**
- Destroys all managed resources
- Updates state file
- Reverse of apply

**Example workflow:**
```bash
cd my-terraform-project/
terraform init          # Initialize
terraform plan          # Preview changes
terraform apply         # Apply changes
# ... use infrastructure ...
terraform destroy       # Clean up
```

---

### Q3: What is Terraform state and why is it important?

**Answer:**

**What is State:**
- JSON file (terraform.tfstate) that tracks infrastructure
- Maps configuration to real-world resources
- Stores metadata and dependencies
- Caches resource attributes

**Why Important:**
1. **Resource Tracking**: Knows what resources it manages
2. **Performance**: Doesn't query cloud provider every time
3. **Collaboration**: Shared state enables team work
4. **Dependency Management**: Understands resource relationships
5. **Change Detection**: Identifies drift

**State File Example:**
```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "resources": [
    {
      "type": "azurerm_resource_group",
      "name": "example",
      "instances": [{
        "attributes": {
          "id": "/subscriptions/.../resourceGroups/my-rg",
          "name": "my-rg",
          "location": "eastus"
        }
      }]
    }
  ]
}
```

**Best Practices:**
- ❌ Never commit state to Git
- ✅ Use remote state (Azure Storage)
- ✅ Enable state locking
- ✅ Regular backups
- ❌ Never manually edit state

---

### Q4: What is a Terraform provider? Give examples for Azure.

**Answer:**

**Provider Definition:**
A provider is a plugin that enables Terraform to interact with APIs of cloud platforms, SaaS providers, and other services.

**Azure Provider Example:**
```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
  
  subscription_id = "xxxxx-xxxxx-xxxxx"  # Optional
  tenant_id       = "xxxxx-xxxxx-xxxxx"  # Optional
}
```

**Popular Providers:**
- **azurerm**: Azure Resource Manager
- **azuread**: Azure Active Directory
- **aws**: Amazon Web Services
- **google**: Google Cloud Platform
- **kubernetes**: Kubernetes
- **helm**: Helm charts
- **random**: Random values
- **null**: Provisioners

**Multiple Provider Instances:**
```hcl
# Default provider
provider "azurerm" {
  features {}
  alias           = "primary"
  subscription_id = "xxxxx-primary"
}

# Secondary provider
provider "azurerm" {
  features {}
  alias           = "secondary"
  subscription_id = "xxxxx-secondary"
}

# Using specific provider
resource "azurerm_resource_group" "example" {
  provider = azurerm.secondary
  name     = "my-rg"
  location = "East US"
}
```

---

### Q5: What are Terraform variables? How do you use them?

**Answer:**

**Variable Types:**
```hcl
# String
variable "location" {
  type        = string
  description = "Azure region"
  default     = "East US"
}

# Number
variable "vm_count" {
  type    = number
  default = 2
}

# Boolean
variable "enable_backup" {
  type    = bool
  default = true
}

# List
variable "availability_zones" {
  type    = list(string)
  default = ["1", "2", "3"]
}

# Map
variable "tags" {
  type = map(string)
  default = {
    Environment = "Production"
    Project     = "MyApp"
  }
}

# Object
variable "vm_config" {
  type = object({
    size     = string
    os_type  = string
    disk_gb  = number
  })
  default = {
    size     = "Standard_B2s"
    os_type  = "Linux"
    disk_gb  = 30
  }
}
```

**Using Variables:**
```hcl
resource "azurerm_resource_group" "example" {
  name     = "my-rg"
  location = var.location        # Reference variable
  tags     = var.tags
}
```

**Providing Values:**

**1. Command line:**
```bash
terraform apply -var="location=West US" -var="vm_count=3"
```

**2. Variable file (terraform.tfvars):**
```hcl
location   = "West US"
vm_count   = 3
tags = {
  Environment = "Production"
}
```

**3. Environment variables:**
```bash
export TF_VAR_location="West US"
export TF_VAR_vm_count=3
terraform apply
```

**4. Interactive prompt:**
```bash
terraform apply
# Prompts for values without defaults
```

**Variable Validation:**
```hcl
variable "location" {
  type        = string
  description = "Azure region"
  
  validation {
    condition     = can(regex("^(East|West|Central)", var.location))
    error_message = "Location must be in East, West, or Central US."
  }
}
```

---

### Q6: What are outputs in Terraform? Why use them?

**Answer:**

**Purpose of Outputs:**
1. Display information after apply
2. Pass data to other configurations
3. Share data between modules
4. Retrieve state information

**Basic Output:**
```hcl
output "resource_group_name" {
  description = "Name of the resource group"
  value       = azurerm_resource_group.example.name
}

output "resource_group_id" {
  description = "ID of the resource group"
  value       = azurerm_resource_group.example.id
}
```

**Sensitive Output:**
```hcl
output "database_password" {
  description = "Database admin password"
  value       = azurerm_mssql_server.example.administrator_login_password
  sensitive   = true  # Won't show in console
}
```

**Complex Output:**
```hcl
output "vm_details" {
  description = "Virtual machine details"
  value = {
    name       = azurerm_linux_virtual_machine.example.name
    private_ip = azurerm_linux_virtual_machine.example.private_ip_address
    public_ip  = azurerm_public_ip.example.ip_address
    size       = azurerm_linux_virtual_machine.example.size
  }
}
```

**Using Outputs:**
```bash
# Show all outputs
terraform output

# Show specific output
terraform output resource_group_name

# Output in JSON format
terraform output -json

# Use in scripts
RG_NAME=$(terraform output -raw resource_group_name)
echo "Resource Group: $RG_NAME"
```

**Module Outputs:**
```hcl
# Module outputs values
# modules/network/outputs.tf
output "vnet_id" {
  value = azurerm_virtual_network.main.id
}

# Root module uses module output
# main.tf
module "network" {
  source = "./modules/network"
}

resource "azurerm_subnet" "example" {
  virtual_network_id = module.network.vnet_id  # Use module output
}
```

---

### Q7: What is a Terraform module?

**Answer:**

**Module Definition:**
A module is a container for multiple resources that are used together. Every Terraform configuration has at least one module (root module).

**Why Use Modules:**
- **Reusability**: Write once, use many times
- **Organization**: Logical grouping of resources
- **Abstraction**: Hide complexity
- **Standardization**: Enforce best practices
- **Maintainability**: Easier to update and test

**Module Structure:**
```
modules/
└── web-app/
    ├── main.tf         # Resources
    ├── variables.tf    # Input variables
    ├── outputs.tf      # Output values
    └── README.md       # Documentation
```

**Module Example:**
```hcl
# modules/web-app/main.tf
variable "name" {
  type = string
}

variable "location" {
  type = string
}

resource "azurerm_resource_group" "main" {
  name     = "${var.name}-rg"
  location = var.location
}

resource "azurerm_app_service_plan" "main" {
  name                = "${var.name}-plan"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  sku {
    tier = "Standard"
    size = "S1"
  }
}

output "resource_group_id" {
  value = azurerm_resource_group.main.id
}
```

**Using the Module:**
```hcl
# main.tf
module "web_app_prod" {
  source   = "./modules/web-app"
  name     = "myapp-prod"
  location = "East US"
}

module "web_app_staging" {
  source   = "./modules/web-app"
  name     = "myapp-staging"
  location = "West US"
}

# Access module outputs
output "prod_rg_id" {
  value = module.web_app_prod.resource_group_id
}
```

**Public Modules:**
```hcl
# Using module from Terraform Registry
module "network" {
  source  = "Azure/network/azurerm"
  version = "3.5.0"
  
  resource_group_name = "my-rg"
  address_space       = "10.0.0.0/16"
  subnet_prefixes     = ["10.0.1.0/24", "10.0.2.0/24"]
  subnet_names        = ["subnet1", "subnet2"]
}
```

---

### Q8: How do you manage secrets in Terraform?

**Answer:**

**❌ Bad Practices:**
```hcl
# NEVER do this!
variable "db_password" {
  default = "MyPassword123!"  # Hardcoded!
}
```

**✅ Good Practices:**

**1. Azure Key Vault:**
```hcl
# Retrieve secret from Key Vault
data "azurerm_key_vault" "existing" {
  name                = "my-keyvault"
  resource_group_name = "my-rg"
}

data "azurerm_key_vault_secret" "db_password" {
  name         = "database-password"
  key_vault_id = data.azurerm_key_vault.existing.id
}

# Use secret
resource "azurerm_mssql_server" "example" {
  administrator_login_password = data.azurerm_key_vault_secret.db_password.value
}
```

**2. Environment Variables:**
```bash
# Set environment variable
export TF_VAR_db_password="SecurePassword123!"

# Use in Terraform
variable "db_password" {
  type      = string
  sensitive = true
}

resource "azurerm_mssql_server" "example" {
  administrator_login_password = var.db_password
}
```

**3. Terraform Cloud/Enterprise:**
```hcl
# Variables stored encrypted in Terraform Cloud
variable "db_password" {
  type      = string
  sensitive = true
  # Value set in Terraform Cloud UI (encrypted)
}
```

**4. Azure Managed Identity:**
```hcl
# Best practice for Azure authentication
provider "azurerm" {
  features {}
  # Uses Azure Managed Identity automatically
  # No credentials needed in code
}
```

**5. Random Password Generation:**
```hcl
resource "random_password" "db_password" {
  length  = 16
  special = true
}

resource "azurerm_key_vault_secret" "db_password" {
  name         = "database-password"
  value        = random_password.db_password.result
  key_vault_id = azurerm_key_vault.example.id
}

resource "azurerm_mssql_server" "example" {
  administrator_login_password = random_password.db_password.result
}
```

**Mark Outputs as Sensitive:**
```hcl
output "connection_string" {
  value     = azurerm_mssql_server.example.connection_string
  sensitive = true  # Won't display in console
}
```

---

### Q9: What is the difference between count and for_each?

**Answer:**

**Count:**
- Creates multiple instances using numeric index
- Index-based (count.index = 0, 1, 2, ...)
- Issues with reordering (deleting middle item shifts indices)

**For_each:**
- Creates multiple instances using map or set
- Key-based identification
- More stable when adding/removing items
- Better for complex scenarios

**Count Example:**
```hcl
variable "vm_count" {
  default = 3
}

resource "azurerm_linux_virtual_machine" "example" {
  count = var.vm_count
  
  name = "vm-${count.index}"  # vm-0, vm-1, vm-2
  # ... other configuration
}

# Reference
output "vm_ids" {
  value = azurerm_linux_virtual_machine.example[*].id
}
```

**Problem with Count:**
```hcl
# If you remove vm-1, vm-2 becomes vm-1 (recreated!)
```

**For_each Example (Map):**
```hcl
variable "vms" {
  type = map(object({
    size = string
    zone = string
  }))
  default = {
    web = {
      size = "Standard_B2s"
      zone = "1"
    }
    api = {
      size = "Standard_D2s_v3"
      zone = "2"
    }
    db = {
      size = "Standard_E2s_v3"
      zone = "3"
    }
  }
}

resource "azurerm_linux_virtual_machine" "example" {
  for_each = var.vms
  
  name = "vm-${each.key}"           # vm-web, vm-api, vm-db
  size = each.value.size
  zone = each.value.zone
  # ... other configuration
}

# Reference
output "web_vm_id" {
  value = azurerm_linux_virtual_machine.example["web"].id
}
```

**For_each Example (Set):**
```hcl
variable "environments" {
  type    = set(string)
  default = ["dev", "staging", "prod"]
}

resource "azurerm_resource_group" "example" {
  for_each = var.environments
  
  name     = "${each.value}-rg"  # dev-rg, staging-rg, prod-rg
  location = "East US"
}
```

**When to Use:**
- **Count**: Simple cases, number of identical resources
- **For_each**: Complex cases, named resources, maps/sets

---

### Q10: Explain Terraform backends. What is remote state?

**Answer:**

**Backend Definition:**
Backend determines where Terraform stores state files and how operations are executed.

**Local Backend (Default):**
```hcl
# State stored locally in terraform.tfstate
# No configuration needed
# ❌ Not suitable for teams
```

**Remote Backend:**
State stored remotely (cloud storage, Terraform Cloud, etc.)

**Azure Storage Backend:**
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "tfstatestore"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
```

**Setup Azure Backend:**
```bash
# 1. Create storage account
az group create --name terraform-state-rg --location eastus

az storage account create \
  --name tfstatestore \
  --resource-group terraform-state-rg \
  --location eastus \
  --sku Standard_LRS

# 2. Create container
az storage container create \
  --name tfstate \
  --account-name tfstatestore

# 3. Get access key
az storage account keys list \
  --resource-group terraform-state-rg \
  --account-name tfstatestore
```

**Initialize with Backend:**
```bash
# Set access key
export ARM_ACCESS_KEY="<storage-account-access-key>"

# Initialize
terraform init
```

**Benefits of Remote State:**
1. **Team Collaboration**: Shared state
2. **State Locking**: Prevents concurrent modifications
3. **Security**: Encrypted storage
4. **Backup**: Automatic versioning
5. **Disaster Recovery**: State not on local machine

**State Locking:**
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "tfstatestore"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
    
    # Automatic locking with Azure Storage
  }
}
```

**Terraform Cloud Backend:**
```hcl
terraform {
  cloud {
    organization = "my-org"
    
    workspaces {
      name = "my-workspace"
    }
  }
}
```

**Best Practices:**
- ✅ Always use remote backend for teams
- ✅ Enable state locking
- ✅ Use encryption at rest
- ✅ Regular backups
- ✅ Access control (RBAC)
- ❌ Never commit backend access keys

---

## 🔥 Intermediate Level Questions

### Q11: How do you import existing Azure resources into Terraform?

**Answer:**

**Import Process:**
```
Existing Azure Resource → Import → Terraform State
                                  ↓
                          Write Configuration
```

**Steps:**

**1. Write Resource Configuration:**
```hcl
# main.tf - Empty configuration skeleton
resource "azurerm_resource_group" "imported" {
  # Will be populated after import
}
```

**2. Get Azure Resource ID:**
```bash
# Find resource ID
az resource show \
  --name existing-rg \
  --resource-group existing-rg \
  --resource-type "Microsoft.Resources/resourceGroups" \
  --query id -o tsv

# Output: /subscriptions/{sub-id}/resourceGroups/existing-rg
```

**3. Import Resource:**
```bash
terraform import azurerm_resource_group.imported \
  /subscriptions/{sub-id}/resourceGroups/existing-rg
```

**4. Verify State:**
```bash
terraform state show azurerm_resource_group.imported
```

**5. Update Configuration:**
```hcl
# main.tf - Fill in details from state
resource "azurerm_resource_group" "imported" {
  name     = "existing-rg"
  location = "East US"
  tags = {
    Environment = "Production"
  }
}
```

**6. Verify Plan:**
```bash
terraform plan
# Should show "No changes"
```

**Complex Example (VM):**
```bash
# Import multiple resources

# 1. Resource Group
terraform import azurerm_resource_group.example /subscriptions/{sub}/resourceGroups/my-rg

# 2. Virtual Network
terraform import azurerm_virtual_network.example /subscriptions/{sub}/resourceGroups/my-rg/providers/Microsoft.Network/virtualNetworks/my-vnet

# 3. Subnet
terraform import azurerm_subnet.example /subscriptions/{sub}/resourceGroups/my-rg/providers/Microsoft.Network/virtualNetworks/my-vnet/subnets/my-subnet

# 4. Network Interface
terraform import azurerm_network_interface.example /subscriptions/{sub}/resourceGroups/my-rg/providers/Microsoft.Network/networkInterfaces/my-nic

# 5. Virtual Machine
terraform import azurerm_linux_virtual_machine.example /subscriptions/{sub}/resourceGroups/my-rg/providers/Microsoft.Compute/virtualMachines/my-vm
```

**Import Multiple Resources Script:**
```bash
#!/bin/bash

SUBSCRIPTION_ID="xxxxx-xxxxx-xxxxx"
RG_NAME="my-rg"

# List of resources to import
declare -A resources=(
  ["azurerm_resource_group.example"]="/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RG_NAME"
  ["azurerm_virtual_network.example"]="/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RG_NAME/providers/Microsoft.Network/virtualNetworks/my-vnet"
)

for resource in "${!resources[@]}"; do
  echo "Importing $resource..."
  terraform import "$resource" "${resources[$resource]}"
done
```

**Challenges:**
- Must write configuration manually
- Complex resources need all dependencies
- No automatic configuration generation (until Terraform 1.5+)

**Terraform 1.5+ Import Block:**
```hcl
import {
  to = azurerm_resource_group.example
  id = "/subscriptions/{sub-id}/resourceGroups/existing-rg"
}

resource "azurerm_resource_group" "example" {
  # Configuration generated automatically with
  # terraform plan -generate-config-out=generated.tf
}
```

---

This is a comprehensive interview guide. Would you like me to continue with more advanced questions and scenario-based problems?

