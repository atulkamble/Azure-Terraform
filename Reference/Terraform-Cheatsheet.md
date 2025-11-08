# Terraform Cheatsheet - Complete Reference

## 🚀 Basic Commands

### Initialization and Setup
```bash
# Initialize Terraform working directory
terraform init

# Initialize with backend migration
terraform init -migrate-state

# Initialize with plugin upgrade
terraform init -upgrade

# Reconfigure backend
terraform init -reconfigure
```

### Planning and Applying
```bash
# Show execution plan
terraform plan

# Save plan to file
terraform plan -out=tfplan

# Apply changes
terraform apply

# Apply without confirmation
terraform apply -auto-approve

# Apply from saved plan
terraform apply tfplan

# Apply with variable file
terraform apply -var-file="prod.tfvars"

# Apply with inline variable
terraform apply -var="location=eastus"
```

### Destroying Resources
```bash
# Destroy all resources
terraform destroy

# Destroy without confirmation
terraform destroy -auto-approve

# Destroy specific resource
terraform destroy -target=azurerm_resource_group.example

# Destroy with variable file
terraform destroy -var-file="prod.tfvars"
```

### State Management
```bash
# List resources in state
terraform state list

# Show specific resource
terraform state show azurerm_resource_group.example

# Remove resource from state
terraform state rm azurerm_resource_group.example

# Move resource in state
terraform state mv azurerm_resource_group.old azurerm_resource_group.new

# Pull remote state
terraform state pull

# Push local state
terraform state push

# Replace provider
terraform state replace-provider hashicorp/azurerm registry.terraform.io/hashicorp/azurerm
```

### Workspace Management
```bash
# List workspaces
terraform workspace list

# Create new workspace
terraform workspace new dev

# Select workspace
terraform workspace select prod

# Show current workspace
terraform workspace show

# Delete workspace
terraform workspace delete dev
```

### Validation and Formatting
```bash
# Validate configuration
terraform validate

# Format configuration files
terraform fmt

# Format recursively
terraform fmt -recursive

# Check formatting
terraform fmt -check

# Format with diff
terraform fmt -diff
```

### Output and Information
```bash
# Show outputs
terraform output

# Show specific output
terraform output resource_group_name

# Show outputs in JSON
terraform output -json

# Show version
terraform version

# Show providers
terraform providers

# Show provider schema
terraform providers schema -json
```

### Import and Tainting
```bash
# Import existing resource
terraform import azurerm_resource_group.example /subscriptions/{id}/resourceGroups/example-rg

# Taint resource (force recreation)
terraform taint azurerm_virtual_machine.example

# Untaint resource
terraform untaint azurerm_virtual_machine.example

# Replace resource
terraform apply -replace="azurerm_virtual_machine.example"
```

### Console and Graph
```bash
# Interactive console
terraform console

# Generate dependency graph
terraform graph

# Generate visual graph (requires graphviz)
terraform graph | dot -Tsvg > graph.svg
```

### Other Commands
```bash
# Unlock state
terraform force-unlock LOCK_ID

# Get modules
terraform get

# Update modules
terraform get -update

# Show current state
terraform show

# Show state in JSON
terraform show -json
```

---

## 📝 Configuration Syntax

### Basic Resource Block
```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "East US"
  
  tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

### Variables
```hcl
# Variable declaration
variable "location" {
  type        = string
  description = "Azure region"
  default     = "East US"
  
  validation {
    condition     = can(regex("^(East|West)", var.location))
    error_message = "Location must be in East or West US."
  }
}

# Variable types
variable "string_var" {
  type    = string
  default = "value"
}

variable "number_var" {
  type    = number
  default = 42
}

variable "bool_var" {
  type    = bool
  default = true
}

variable "list_var" {
  type    = list(string)
  default = ["item1", "item2"]
}

variable "map_var" {
  type = map(string)
  default = {
    key1 = "value1"
    key2 = "value2"
  }
}

variable "object_var" {
  type = object({
    name = string
    age  = number
  })
}

# Using variables
resource "azurerm_resource_group" "example" {
  name     = var.location
  location = var.location
}
```

### Outputs
```hcl
output "resource_group_id" {
  description = "The ID of the resource group"
  value       = azurerm_resource_group.example.id
  sensitive   = false
}

output "connection_string" {
  description = "Database connection string"
  value       = azurerm_sql_server.example.connection_string
  sensitive   = true
}
```

### Locals
```hcl
locals {
  common_tags = {
    Environment = "Production"
    ManagedBy   = "Terraform"
    Project     = "MyProject"
  }
  
  resource_name = "${var.prefix}-${var.environment}-${var.location}"
  
  # Complex expressions
  filtered_items = [for item in var.items : item if item.enabled]
}

# Using locals
resource "azurerm_resource_group" "example" {
  name     = local.resource_name
  location = var.location
  tags     = local.common_tags
}
```

### Data Sources
```hcl
data "azurerm_resource_group" "existing" {
  name = "existing-rg"
}

data "azurerm_client_config" "current" {}

# Using data sources
resource "azurerm_key_vault" "example" {
  name                = "keyvault"
  location            = data.azurerm_resource_group.existing.location
  tenant_id           = data.azurerm_client_config.current.tenant_id
  resource_group_name = data.azurerm_resource_group.existing.name
}
```

---

## 🔄 Advanced Patterns

### Count
```hcl
resource "azurerm_resource_group" "example" {
  count    = 3
  name     = "rg-${count.index}"
  location = "East US"
}

# Reference with count
output "rg_ids" {
  value = azurerm_resource_group.example[*].id
}
```

### For Each
```hcl
variable "resource_groups" {
  type = map(object({
    location = string
  }))
  default = {
    rg1 = { location = "East US" }
    rg2 = { location = "West US" }
  }
}

resource "azurerm_resource_group" "example" {
  for_each = var.resource_groups
  
  name     = each.key
  location = each.value.location
}

# Reference with for_each
output "rg_ids" {
  value = { for k, rg in azurerm_resource_group.example : k => rg.id }
}
```

### Dynamic Blocks
```hcl
resource "azurerm_network_security_group" "example" {
  name                = "nsg"
  location            = var.location
  resource_group_name = var.resource_group_name

  dynamic "security_rule" {
    for_each = var.security_rules
    content {
      name                       = security_rule.value.name
      priority                   = security_rule.value.priority
      direction                  = security_rule.value.direction
      access                     = security_rule.value.access
      protocol                   = security_rule.value.protocol
      source_port_range          = security_rule.value.source_port_range
      destination_port_range     = security_rule.value.destination_port_range
      source_address_prefix      = security_rule.value.source_address_prefix
      destination_address_prefix = security_rule.value.destination_address_prefix
    }
  }
}
```

### Conditional Expressions
```hcl
resource "azurerm_resource_group" "example" {
  name     = var.environment == "prod" ? "prod-rg" : "dev-rg"
  location = var.location
}

# Conditional resource creation
resource "azurerm_storage_account" "example" {
  count = var.create_storage ? 1 : 0
  
  name                     = "storage"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}
```

### Lifecycle Rules
```hcl
resource "azurerm_resource_group" "example" {
  name     = "example-rg"
  location = "East US"
  
  lifecycle {
    create_before_destroy = true
    prevent_destroy       = true
    ignore_changes        = [tags]
  }
}
```

---

## 🔧 Built-in Functions

### String Functions
```hcl
# String manipulation
upper("hello")                    # "HELLO"
lower("HELLO")                    # "hello"
title("hello world")              # "Hello World"
trim("  hello  ", " ")           # "hello"
trimprefix("helloworld", "hello") # "world"
trimsuffix("helloworld", "world") # "hello"
substr("hello", 1, 3)            # "ell"
replace("hello", "l", "L")       # "heLLo"

# String joining/splitting
join("-", ["a", "b", "c"])       # "a-b-c"
split("-", "a-b-c")              # ["a", "b", "c"]
format("Hello, %s!", "World")    # "Hello, World!"
formatlist("Hello, %s!", ["A", "B"]) # ["Hello, A!", "Hello, B!"]
```

### Collection Functions
```hcl
# Lists
length([1, 2, 3])                # 3
concat([1, 2], [3, 4])          # [1, 2, 3, 4]
contains([1, 2, 3], 2)          # true
distinct([1, 2, 2, 3])          # [1, 2, 3]
flatten([[1, 2], [3, 4]])       # [1, 2, 3, 4]
reverse([1, 2, 3])              # [3, 2, 1]
slice([1, 2, 3, 4], 1, 3)       # [2, 3]
sort([3, 1, 2])                 # [1, 2, 3]

# Maps
lookup(map, key, default)
merge(map1, map2)
keys({a = 1, b = 2})            # ["a", "b"]
values({a = 1, b = 2})          # [1, 2]
```

### Numeric Functions
```hcl
abs(-5)                          # 5
ceil(3.3)                        # 4
floor(3.9)                       # 3
max(1, 2, 3)                     # 3
min(1, 2, 3)                     # 1
pow(2, 3)                        # 8
signum(-5)                       # -1
```

### Encoding Functions
```hcl
base64encode("hello")
base64decode("aGVsbG8=")
jsonencode({a = 1, b = 2})
jsondecode('{"a":1,"b":2}')
yamlencode({a = 1, b = 2})
yamldecode("a: 1\nb: 2")
urlencode("hello world")
```

### Filesystem Functions
```hcl
file("path/to/file")
fileexists("path/to/file")
fileset(".", "*.tf")
templatefile("template.tpl", {var = "value"})
```

### Date/Time Functions
```hcl
timestamp()                      # "2025-11-08T12:00:00Z"
formatdate("YYYY-MM-DD", timestamp())
timeadd(timestamp(), "1h")
```

### IP Network Functions
```hcl
cidrhost("10.0.0.0/24", 5)      # "10.0.0.5"
cidrnetmask("10.0.0.0/24")      # "255.255.255.0"
cidrsubnet("10.0.0.0/16", 8, 1) # "10.0.1.0/24"
```

### Type Conversion Functions
```hcl
tostring(42)
tonumber("42")
tobool("true")
tolist([1, 2, 3])
tomap({a = 1, b = 2})
toset([1, 2, 2, 3])             # {1, 2, 3}
```

### Other Functions
```hcl
can(expression)                  # Try expression, return true/false
try(expression1, expression2)    # Try first, fallback to second
coalesce("", "", "first")       # "first" (first non-empty)
coalescelist([], [1, 2])        # [1, 2]
```

---

## 🎯 Best Practices

### 1. File Structure
```
project/
├── main.tf              # Main resources
├── variables.tf         # Variable definitions
├── outputs.tf          # Output definitions
├── providers.tf        # Provider configuration
├── terraform.tfvars    # Variable values (gitignored)
├── versions.tf         # Version constraints
└── modules/
    └── module-name/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### 2. Naming Conventions
```hcl
# Resources: type_name_descriptor
resource "azurerm_resource_group" "web_app_rg" {}

# Variables: descriptive_name
variable "environment_name" {}

# Use consistent prefixes
locals {
  prefix = "${var.project}-${var.environment}"
}
```

### 3. State Management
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

### 4. Version Pinning
```hcl
terraform {
  required_version = ">= 1.0.0, < 2.0.0"
  
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}
```

---

## 🐛 Common Issues and Solutions

### Issue: State Lock
```bash
# Solution: Force unlock (use with caution)
terraform force-unlock LOCK_ID
```

### Issue: Resource Already Exists
```bash
# Solution: Import existing resource
terraform import azurerm_resource_group.example /subscriptions/{id}/resourceGroups/name
```

### Issue: Provider Plugin Error
```bash
# Solution: Re-initialize
terraform init -upgrade
```

### Issue: Circular Dependency
```hcl
# Solution: Use depends_on
resource "azurerm_resource_group" "example" {
  depends_on = [azurerm_virtual_network.example]
}
```

---

## 📊 Performance Tips

1. **Use Remote State**: Store state in Azure Storage
2. **Parallelize**: Terraform automatically parallelizes operations
3. **Target Resources**: Use `-target` for specific resources
4. **Workspace Separation**: Use workspaces for environments
5. **Module Caching**: Reuse modules across projects
6. **Partial Configuration**: Use `-var-file` for different environments

---

## 🔐 Security Checklist

- [ ] Never commit `.tfstate` files
- [ ] Use remote state with encryption
- [ ] Store secrets in Azure Key Vault
- [ ] Use service principals with minimal permissions
- [ ] Enable state locking
- [ ] Use `.gitignore` for sensitive files
- [ ] Implement RBAC on state storage
- [ ] Regular state backups
- [ ] Use encrypted backends
- [ ] Audit Terraform operations
