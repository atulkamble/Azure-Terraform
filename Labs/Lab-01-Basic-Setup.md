# Lab 1: Basic Infrastructure Setup

## 🎯 Objective
Set up your first Azure infrastructure using Terraform, including a resource group, virtual network, and storage account.

## ⏱️ Duration
30-45 minutes

## 📋 Prerequisites
- Azure subscription
- Terraform installed (1.0+)
- Azure CLI installed
- Code editor (VS Code recommended)
- Basic command line knowledge

---

## Part 1: Environment Setup

### Step 1: Verify Installations

```bash
# Check Terraform version
terraform version
# Expected: Terraform v1.0.0 or higher

# Check Azure CLI
az version
# Expected: azure-cli version 2.30.0 or higher

# Check Azure CLI login
az account show
# If not logged in:
az login
```

### Step 2: Create Project Structure

```bash
# Create project directory
mkdir terraform-lab-01
cd terraform-lab-01

# Create file structure
touch main.tf
touch variables.tf
touch outputs.tf
touch providers.tf
touch terraform.tfvars
touch .gitignore
```

### Step 3: Configure .gitignore

```bash
# .gitignore
cat << EOF > .gitignore
# Local .terraform directories
**/.terraform/*

# .tfstate files
*.tfstate
*.tfstate.*

# Crash log files
crash.log
crash.*.log

# Exclude all .tfvars files
*.tfvars
*.tfvars.json

# Ignore override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Ignore CLI configuration files
.terraformrc
terraform.rc

# Mac
.DS_Store
EOF
```

---

## Part 2: Write Terraform Configuration

### Step 1: Configure Provider (providers.tf)

```hcl
# providers.tf
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {
    resource_group {
      prevent_deletion_if_contains_resources = false
    }
  }
}
```

### Step 2: Define Variables (variables.tf)

```hcl
# variables.tf
variable "location" {
  description = "Azure region for resources"
  type        = string
  default     = "East US"
}

variable "environment" {
  description = "Environment name"
  type        = string
  default     = "lab"
  
  validation {
    condition     = contains(["dev", "staging", "prod", "lab"], var.environment)
    error_message = "Environment must be dev, staging, prod, or lab."
  }
}

variable "project_name" {
  description = "Project name"
  type        = string
}

variable "vnet_address_space" {
  description = "Address space for VNet"
  type        = list(string)
  default     = ["10.0.0.0/16"]
}

variable "subnet_prefixes" {
  description = "Subnet address prefixes"
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24"]
}

variable "subnet_names" {
  description = "Subnet names"
  type        = list(string)
  default     = ["web-subnet", "app-subnet"]
}

variable "storage_account_tier" {
  description = "Storage account tier"
  type        = string
  default     = "Standard"
  
  validation {
    condition     = contains(["Standard", "Premium"], var.storage_account_tier)
    error_message = "Storage account tier must be Standard or Premium."
  }
}

variable "storage_replication_type" {
  description = "Storage replication type"
  type        = string
  default     = "LRS"
  
  validation {
    condition     = contains(["LRS", "GRS", "RAGRS", "ZRS"], var.storage_replication_type)
    error_message = "Invalid replication type."
  }
}

variable "tags" {
  description = "Tags to apply to resources"
  type        = map(string)
  default = {
    ManagedBy = "Terraform"
  }
}
```

### Step 3: Create Main Resources (main.tf)

```hcl
# main.tf

# Generate random suffix for unique names
resource "random_string" "suffix" {
  length  = 8
  special = false
  upper   = false
}

# Local variables
locals {
  resource_suffix = random_string.suffix.result
  common_tags = merge(
    var.tags,
    {
      Environment = var.environment
      Project     = var.project_name
      Lab         = "Lab-01"
      CreatedBy   = "Terraform"
    }
  )
}

# Resource Group
resource "azurerm_resource_group" "main" {
  name     = "${var.project_name}-${var.environment}-rg"
  location = var.location
  tags     = local.common_tags
}

# Virtual Network
resource "azurerm_virtual_network" "main" {
  name                = "${var.project_name}-${var.environment}-vnet"
  address_space       = var.vnet_address_space
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  
  tags = local.common_tags
}

# Subnets
resource "azurerm_subnet" "subnets" {
  count                = length(var.subnet_names)
  name                 = var.subnet_names[count.index]
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = [var.subnet_prefixes[count.index]]
}

# Network Security Group
resource "azurerm_network_security_group" "main" {
  name                = "${var.project_name}-${var.environment}-nsg"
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
  
  tags = local.common_tags
}

# Associate NSG with Subnets
resource "azurerm_subnet_network_security_group_association" "main" {
  count                     = length(azurerm_subnet.subnets)
  subnet_id                 = azurerm_subnet.subnets[count.index].id
  network_security_group_id = azurerm_network_security_group.main.id
}

# Storage Account
resource "azurerm_storage_account" "main" {
  name                     = "${var.project_name}${var.environment}${local.resource_suffix}"
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = var.storage_account_tier
  account_replication_type = var.storage_replication_type
  account_kind             = "StorageV2"
  
  min_tls_version = "TLS1_2"
  
  blob_properties {
    versioning_enabled = true
    
    delete_retention_policy {
      days = 7
    }
    
    container_delete_retention_policy {
      days = 7
    }
  }
  
  tags = local.common_tags
}

# Storage Container
resource "azurerm_storage_container" "main" {
  name                  = "data"
  storage_account_name  = azurerm_storage_account.main.name
  container_access_type = "private"
}

# Additional Storage Container for Logs
resource "azurerm_storage_container" "logs" {
  name                  = "logs"
  storage_account_name  = azurerm_storage_account.main.name
  container_access_type = "private"
}
```

### Step 4: Define Outputs (outputs.tf)

```hcl
# outputs.tf
output "resource_group_name" {
  description = "Name of the resource group"
  value       = azurerm_resource_group.main.name
}

output "resource_group_id" {
  description = "ID of the resource group"
  value       = azurerm_resource_group.main.id
}

output "resource_group_location" {
  description = "Location of the resource group"
  value       = azurerm_resource_group.main.location
}

output "vnet_name" {
  description = "Name of the virtual network"
  value       = azurerm_virtual_network.main.name
}

output "vnet_id" {
  description = "ID of the virtual network"
  value       = azurerm_virtual_network.main.id
}

output "vnet_address_space" {
  description = "Address space of the virtual network"
  value       = azurerm_virtual_network.main.address_space
}

output "subnet_ids" {
  description = "IDs of the subnets"
  value       = azurerm_subnet.subnets[*].id
}

output "subnet_names" {
  description = "Names of the subnets"
  value       = azurerm_subnet.subnets[*].name
}

output "storage_account_name" {
  description = "Name of the storage account"
  value       = azurerm_storage_account.main.name
}

output "storage_account_id" {
  description = "ID of the storage account"
  value       = azurerm_storage_account.main.id
}

output "storage_account_primary_blob_endpoint" {
  description = "Primary blob endpoint"
  value       = azurerm_storage_account.main.primary_blob_endpoint
}

output "storage_account_primary_access_key" {
  description = "Primary access key for storage account"
  value       = azurerm_storage_account.main.primary_access_key
  sensitive   = true
}

output "nsg_id" {
  description = "ID of the network security group"
  value       = azurerm_network_security_group.main.id
}

output "summary" {
  description = "Summary of created resources"
  value = {
    resource_group   = azurerm_resource_group.main.name
    location         = azurerm_resource_group.main.location
    vnet_name        = azurerm_virtual_network.main.name
    subnet_count     = length(azurerm_subnet.subnets)
    storage_account  = azurerm_storage_account.main.name
  }
}
```

### Step 5: Set Variable Values (terraform.tfvars)

```hcl
# terraform.tfvars
project_name             = "myproject"
environment              = "lab"
location                 = "East US"
vnet_address_space       = ["10.0.0.0/16"]
subnet_prefixes          = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
subnet_names             = ["web-subnet", "app-subnet", "db-subnet"]
storage_account_tier     = "Standard"
storage_replication_type = "LRS"

tags = {
  ManagedBy   = "Terraform"
  Department  = "IT"
  CostCenter  = "Engineering"
}
```

---

## Part 3: Deploy Infrastructure

### Step 1: Initialize Terraform

```bash
# Initialize Terraform
terraform init

# Expected output:
# - Downloading Azure provider
# - Downloading Random provider
# - Backend initialized
```

### Step 2: Format and Validate

```bash
# Format code
terraform fmt

# Validate configuration
terraform validate

# Expected: Success! The configuration is valid.
```

### Step 3: Plan Deployment

```bash
# Create execution plan
terraform plan

# Save plan to file (optional)
terraform plan -out=tfplan

# Review the plan:
# - How many resources will be created?
# - What are the resource names?
# - Are there any warnings?
```

### Step 4: Apply Configuration

```bash
# Apply changes
terraform apply

# Review the plan again
# Type 'yes' to confirm

# Or apply with auto-approve (use with caution)
terraform apply -auto-approve
```

### Step 5: Verify Deployment

```bash
# View outputs
terraform output

# View specific output
terraform output resource_group_name

# View sensitive output
terraform output -raw storage_account_primary_access_key

# List all resources in state
terraform state list

# Show specific resource
terraform state show azurerm_resource_group.main
```

---

## Part 4: Verify in Azure Portal

### Step 1: Login to Azure Portal
1. Go to https://portal.azure.com
2. Navigate to Resource Groups
3. Find your resource group (`myproject-lab-rg`)

### Step 2: Verify Resources
Check that the following resources exist:
- ✅ Resource Group
- ✅ Virtual Network
- ✅ 3 Subnets
- ✅ Network Security Group
- ✅ Storage Account
- ✅ 2 Storage Containers

### Step 3: Check Resource Configuration
1. Click on Virtual Network
   - Verify address space: 10.0.0.0/16
   - Verify 3 subnets with correct address ranges
   - Check tags

2. Click on Storage Account
   - Verify replication type: LRS
   - Verify containers: data, logs
   - Check blob versioning is enabled

3. Click on NSG
   - Verify security rules (HTTP, HTTPS)
   - Check subnet associations

---

## Part 5: Make Changes

### Step 1: Add a New Subnet

Edit `terraform.tfvars`:
```hcl
subnet_prefixes = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24", "10.0.4.0/24"]
subnet_names    = ["web-subnet", "app-subnet", "db-subnet", "mgmt-subnet"]
```

### Step 2: Apply Changes

```bash
# Plan the change
terraform plan

# Expected: 1 to add (new subnet)

# Apply the change
terraform apply
```

### Step 3: Add Storage Container

Add to `main.tf`:
```hcl
resource "azurerm_storage_container" "backups" {
  name                  = "backups"
  storage_account_name  = azurerm_storage_account.main.name
  container_access_type = "private"
}
```

Apply:
```bash
terraform apply
```

---

## Part 6: Explore Terraform Commands

### State Management

```bash
# List all resources
terraform state list

# Show resource details
terraform state show azurerm_storage_account.main

# Pull current state
terraform state pull > current-state.json

# Refresh state
terraform refresh
```

### Graph and Console

```bash
# Generate dependency graph
terraform graph

# Install graphviz (macOS)
brew install graphviz

# Generate visual graph
terraform graph | dot -Tpng > graph.png
open graph.png

# Interactive console
terraform console
# Try: var.project_name
# Try: azurerm_resource_group.main.name
# Try: azurerm_subnet.subnets[0].address_prefixes
# Exit with: exit
```

### Targeting Specific Resources

```bash
# Plan for specific resource
terraform plan -target=azurerm_storage_account.main

# Apply to specific resource
terraform apply -target=azurerm_storage_account.main
```

---

## Part 7: Clean Up

### Step 1: Destroy Resources

```bash
# Plan destruction
terraform plan -destroy

# Destroy all resources
terraform destroy

# Type 'yes' to confirm

# Or destroy with auto-approve
terraform destroy -auto-approve
```

### Step 2: Verify Deletion

```bash
# Check Azure Portal
# Resource group should be deleted

# Verify in CLI
az group exists --name myproject-lab-rg
# Should return: false
```

### Step 3: Clean Local Files

```bash
# Remove state files (if not using remote backend)
rm -f terraform.tfstate
rm -f terraform.tfstate.backup
rm -f tfplan
rm -rf .terraform
rm -f .terraform.lock.hcl
```

---

## 🎓 Quiz

1. **What does `terraform init` do?**
   - Downloads providers
   - Initializes backend
   - Prepares working directory

2. **What's the difference between `terraform plan` and `terraform apply`?**
   - Plan shows changes without applying
   - Apply actually creates/modifies resources

3. **Why use `random_string` resource?**
   - Creates unique names to avoid conflicts

4. **What does `count` do in subnet creation?**
   - Creates multiple subnets based on list length

5. **Why mark outputs as `sensitive`?**
   - Prevents displaying secrets in console

---

## 📝 Exercises

### Exercise 1: Modify Configuration
- Change location to "West US"
- Change storage replication to "GRS"
- Add a new security rule for SSH (port 22)
- Apply changes

### Exercise 2: Add Resources
- Add a public IP address
- Add a log analytics workspace
- Add diagnostic settings for the storage account

### Exercise 3: Use Variables
- Create dev, staging, prod tfvars files
- Deploy to multiple environments using workspaces

### Exercise 4: Outputs
- Add more outputs for subnet details
- Create output for all resource IDs
- Export outputs to JSON file

---

## ✅ Success Criteria

- [x] All resources deployed successfully
- [x] No errors in terraform validate
- [x] Resources visible in Azure Portal
- [x] Can make changes and re-apply
- [x] Can destroy all resources cleanly
- [x] Understand terraform workflow
- [x] Comfortable with basic commands

---

## 📚 What You Learned

✅ Project structure and organization  
✅ Provider configuration  
✅ Variable definition and usage  
✅ Resource creation (RG, VNet, Storage)  
✅ Output values  
✅ Terraform workflow (init, plan, apply, destroy)  
✅ State management basics  
✅ Making infrastructure changes  
✅ Terraform CLI commands  

---

## ➡️ Next Steps

Continue to [Lab 2: Web Application Deployment](./Lab-02-Web-App.md) where you'll:
- Deploy App Service
- Configure custom domain
- Set up SSL/TLS
- Implement CI/CD
- Add monitoring

---

## 🆘 Troubleshooting

### Issue: "terraform: command not found"
**Solution:** Install Terraform from https://www.terraform.io/downloads

### Issue: "Azure provider authentication error"
**Solution:** Run `az login` and verify with `az account show`

### Issue: "Resource already exists"
**Solution:** Change project_name or use random suffix

### Issue: "Quota exceeded"
**Solution:** Check Azure subscription limits or change region

### Issue: "Invalid storage account name"
**Solution:** Storage names must be lowercase, 3-24 chars, alphanumeric only

---

## 📖 Additional Resources

- [Terraform Azure Provider Documentation](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Azure CLI Reference](https://docs.microsoft.com/en-us/cli/azure/)
- [Terraform Language Documentation](https://www.terraform.io/language)
