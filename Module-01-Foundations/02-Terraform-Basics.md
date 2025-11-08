# Module 1.2: Terraform Basics

## 🎯 Learning Objectives
- Understand Terraform architecture
- Learn core Terraform concepts
- Master Terraform workflow
- Understand state management basics

---

## 🏗️ Terraform Architecture

```
┌─────────────────────────────────────────────────┐
│           Terraform Core Engine                  │
│  ┌──────────────┐      ┌──────────────┐        │
│  │   Config     │──────▶│  Plan/Apply  │        │
│  │   Parser     │      │    Engine    │        │
│  └──────────────┘      └──────────────┘        │
│         │                      │                │
│         ▼                      ▼                │
│  ┌──────────────┐      ┌──────────────┐        │
│  │    State     │◀─────▶│  Provider    │        │
│  │   Manager    │      │   Plugins    │        │
│  └──────────────┘      └──────────────┘        │
└─────────────────────────────────────────────────┘
                 │
                 ▼
        ┌────────────────┐
        │  Azure/AWS/GCP │
        │   Resources    │
        └────────────────┘
```

### Components:

1. **Terraform Core**
   - Reads configuration files
   - Builds resource graph
   - Manages state
   - Orchestrates providers

2. **Providers**
   - Plugins for specific platforms (Azure, AWS, etc.)
   - Handle API interactions
   - Resource CRUD operations
   - Authentication

3. **State**
   - Tracks infrastructure
   - Maps resources to configuration
   - Stores metadata
   - Enables collaboration

---

## 📋 Core Concepts

### 1. **Configuration Files (.tf)**
```hcl
# main.tf - Your infrastructure definition
resource "azurerm_resource_group" "example" {
  name     = "my-resource-group"
  location = "East US"
}
```

### 2. **Resources**
The building blocks of infrastructure.

```hcl
resource "PROVIDER_TYPE" "LOCAL_NAME" {
  argument1 = value1
  argument2 = value2
}
```

**Example:**
```hcl
resource "azurerm_storage_account" "storage" {
  name                     = "mystorageaccount"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

### 3. **Providers**
Plugins that interact with cloud platforms.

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
}
```

### 4. **Variables**
Input values for your configuration.

```hcl
variable "location" {
  description = "Azure region for resources"
  type        = string
  default     = "East US"
}

# Usage
resource "azurerm_resource_group" "example" {
  name     = "my-rg"
  location = var.location
}
```

### 5. **Outputs**
Values to display or pass to other configurations.

```hcl
output "resource_group_id" {
  description = "The ID of the resource group"
  value       = azurerm_resource_group.example.id
}
```

### 6. **State**
Terraform's database of your infrastructure.

```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "resources": [
    {
      "type": "azurerm_resource_group",
      "name": "example",
      "instances": [...]
    }
  ]
}
```

---

## 🔄 Terraform Workflow

### The Three-Step Workflow

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│   INIT   │────▶│   PLAN   │────▶│  APPLY   │
└──────────┘     └──────────┘     └──────────┘
     │                 │                 │
     ▼                 ▼                 ▼
Download          Preview          Create
Providers         Changes          Resources
```

### 1. **terraform init**
Initializes the working directory.

```bash
terraform init
```

**What it does:**
- Downloads provider plugins
- Initializes backend
- Downloads modules
- Prepares working directory

**Output:**
```
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/azurerm versions matching "~> 3.0"...
- Installing hashicorp/azurerm v3.80.0...
Terraform has been successfully initialized!
```

### 2. **terraform plan**
Creates an execution plan.

```bash
terraform plan
```

**What it does:**
- Reads configuration
- Queries current state
- Compares desired vs current state
- Shows what will change

**Output:**
```
Terraform will perform the following actions:

  # azurerm_resource_group.example will be created
  + resource "azurerm_resource_group" "example" {
      + id       = (known after apply)
      + location = "eastus"
      + name     = "my-resource-group"
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

**Symbols:**
- `+` Create new resource
- `-` Delete resource
- `~` Update in-place
- `-/+` Delete then create (replace)

### 3. **terraform apply**
Applies the changes.

```bash
terraform apply
```

**What it does:**
- Shows plan (same as terraform plan)
- Asks for confirmation
- Creates/updates/deletes resources
- Updates state file

**Output:**
```
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

azurerm_resource_group.example: Creating...
azurerm_resource_group.example: Creation complete after 2s

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

### 4. **terraform destroy**
Destroys managed infrastructure.

```bash
terraform destroy
```

**What it does:**
- Shows plan for destruction
- Asks for confirmation
- Deletes all resources
- Updates state file

---

## 📄 Configuration File Structure

### Recommended File Organization

```
project/
├── main.tf              # Main resource definitions
├── variables.tf         # Input variable declarations
├── outputs.tf          # Output value declarations
├── providers.tf        # Provider configurations
├── versions.tf         # Terraform and provider versions
├── terraform.tfvars    # Variable values (gitignore this!)
└── README.md           # Documentation
```

### main.tf
```hcl
# Main resource definitions
resource "azurerm_resource_group" "main" {
  name     = var.resource_group_name
  location = var.location
  tags     = var.tags
}

resource "azurerm_virtual_network" "main" {
  name                = "${var.prefix}-vnet"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  address_space       = ["10.0.0.0/16"]
}
```

### variables.tf
```hcl
variable "resource_group_name" {
  description = "Name of the resource group"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "East US"
}

variable "prefix" {
  description = "Prefix for resource names"
  type        = string
}

variable "tags" {
  description = "Tags to apply to resources"
  type        = map(string)
  default     = {}
}
```

### outputs.tf
```hcl
output "resource_group_name" {
  description = "Name of the resource group"
  value       = azurerm_resource_group.main.name
}

output "vnet_id" {
  description = "ID of the virtual network"
  value       = azurerm_virtual_network.main.id
}
```

### providers.tf
```hcl
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}
```

### terraform.tfvars
```hcl
resource_group_name = "my-app-rg"
location           = "East US"
prefix             = "myapp"

tags = {
  Environment = "Development"
  Project     = "MyApp"
  ManagedBy   = "Terraform"
}
```

---

## 💾 State Management Basics

### What is State?

Terraform state is a JSON file that contains:
- Resource mappings
- Resource metadata
- Dependencies
- Provider configurations

### terraform.tfstate (Example)
```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "serial": 1,
  "lineage": "unique-id",
  "resources": [
    {
      "mode": "managed",
      "type": "azurerm_resource_group",
      "name": "example",
      "provider": "provider[\"registry.terraform.io/hashicorp/azurerm\"]",
      "instances": [
        {
          "schema_version": 0,
          "attributes": {
            "id": "/subscriptions/.../resourceGroups/my-rg",
            "location": "eastus",
            "name": "my-rg",
            "tags": {}
          }
        }
      ]
    }
  ]
}
```

### State Commands

```bash
# List resources in state
terraform state list

# Show specific resource
terraform state show azurerm_resource_group.example

# Remove resource from state (doesn't delete in Azure)
terraform state rm azurerm_resource_group.example

# Import existing resource
terraform import azurerm_resource_group.example /subscriptions/.../resourceGroups/existing-rg

# Pull remote state
terraform state pull

# Backup state
cp terraform.tfstate terraform.tfstate.backup
```

### ⚠️ State Best Practices

1. **Never edit state manually** ❌
2. **Use remote state for teams** ✅
3. **Enable state locking** ✅
4. **Regular backups** ✅
5. **Never commit state to Git** ❌
6. **Use workspaces for environments** ✅

---

## 🎨 HCL Syntax Basics

### Comments
```hcl
# Single line comment

// Also single line

/*
Multi-line
comment
*/
```

### Strings
```hcl
simple = "Hello, World!"
multiline = <<EOT
This is a
multi-line string
EOT

interpolation = "Hello, ${var.name}!"
```

### Numbers and Booleans
```hcl
count   = 5
price   = 19.99
enabled = true
disabled = false
```

### Lists
```hcl
availability_zones = ["zone-a", "zone-b", "zone-c"]
ports             = [80, 443, 8080]
```

### Maps
```hcl
tags = {
  Environment = "Production"
  Project     = "MyApp"
}
```

### Blocks
```hcl
resource "azurerm_resource_group" "example" {
  name     = "my-rg"
  location = "East US"
  
  tags = {
    Environment = "Dev"
  }
}
```

---

## 🔍 Understanding Resource Graph

Terraform builds a dependency graph:

```
┌─────────────────────┐
│  Resource Group     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Virtual Network    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│      Subnet         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Network Interface  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Virtual Machine    │
└─────────────────────┘
```

**View the graph:**
```bash
terraform graph | dot -Tpng > graph.png
```

---

## 💡 Important Points to Remember

### ✅ DO's

1. **Always run `terraform plan` before `apply`**
2. **Use version control for all .tf files**
3. **Use meaningful resource names**
4. **Add comments for complex logic**
5. **Use variables for reusable values**
6. **Document your code**
7. **Test in development first**
8. **Use consistent naming conventions**

### ❌ DON'Ts

1. **Don't commit state files**
2. **Don't manually edit resources in Azure Portal**
3. **Don't skip the plan step**
4. **Don't hardcode sensitive values**
5. **Don't delete state files**
6. **Don't use deprecated syntax**
7. **Don't ignore warnings**
8. **Don't apply without reviewing plan**

---

## 🎓 Quiz

1. What are the three main steps in the Terraform workflow?
2. What does `terraform plan` do?
3. What is Terraform state used for?
4. What does the `+` symbol mean in a plan output?
5. Should you commit terraform.tfstate to Git?

### Answers
1. Init, Plan, Apply
2. Creates an execution plan showing what will change
3. Tracks infrastructure and maps resources to configuration
4. A new resource will be created
5. No, never commit state files to version control

---

## 🚀 Practical Exercise

### Exercise 1: Your First Terraform Configuration

Create a simple resource group:

```hcl
# main.tf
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
}

resource "azurerm_resource_group" "learning" {
  name     = "terraform-learning-rg"
  location = "East US"
  
  tags = {
    Environment = "Learning"
    Course      = "Terraform Basics"
  }
}

output "resource_group_id" {
  value = azurerm_resource_group.learning.id
}
```

**Steps:**
1. Save the code above as `main.tf`
2. Run `terraform init`
3. Run `terraform plan`
4. Run `terraform apply`
5. Verify in Azure Portal
6. Run `terraform destroy` when done

---

## 📚 Additional Resources

- [Terraform Language Documentation](https://www.terraform.io/language)
- [Azure Provider Documentation](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Terraform State Documentation](https://www.terraform.io/language/state)
- [HCL Native Syntax Specification](https://github.com/hashicorp/hcl)

---

## ➡️ Next Steps

In the next module, we'll cover **Azure Fundamentals** where you'll learn:
- Azure core concepts
- Azure resource hierarchy
- Azure regions and availability zones
- Azure naming conventions

[Continue to Module 1.3: Azure Fundamentals →](./03-Azure-Fundamentals.md)
