# Module 1.4: Environment Setup

## 🎯 Learning Objectives
- Install and configure Terraform
- Set up Azure CLI
- Configure authentication
- Set up development environment
- Create first Terraform project
- Configure remote state storage

---

## 🛠️ Prerequisites

### System Requirements
- **Operating System**: Windows 10+, macOS 10.15+, or Linux
- **RAM**: Minimum 4GB (8GB recommended)
- **Disk Space**: 10GB free space
- **Internet**: Stable connection for downloading tools

### Accounts Required
- **Azure Account**: Sign up at [azure.microsoft.com](https://azure.microsoft.com/free/)
  - Free tier available ($200 credit for 30 days)
- **GitHub Account**: For version control (optional but recommended)

---

## 📦 Step 1: Install Terraform

### Windows (using Chocolatey)

```powershell
# Install Chocolatey if not already installed
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

# Install Terraform
choco install terraform -y

# Verify installation
terraform version
```

### Windows (Manual Installation)

1. Download from [terraform.io/downloads](https://www.terraform.io/downloads)
2. Extract ZIP file
3. Move `terraform.exe` to `C:\terraform`
4. Add to PATH:
   ```powershell
   # Add to system PATH
   [Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\terraform", "Machine")
   ```

### macOS (using Homebrew)

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Terraform
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Verify installation
terraform version
```

### macOS (Manual Installation)

```bash
# Download and install
cd ~/Downloads
curl -O https://releases.hashicorp.com/terraform/1.6.6/terraform_1.6.6_darwin_amd64.zip
unzip terraform_1.6.6_darwin_amd64.zip
sudo mv terraform /usr/local/bin/
sudo chmod +x /usr/local/bin/terraform

# Verify
terraform version
```

### Linux (Ubuntu/Debian)

```bash
# Install required packages
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common

# Add HashiCorp GPG key
wget -O- https://apt.releases.hashicorp.com/gpg | \
gpg --dearmor | \
sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Add repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list

# Install Terraform
sudo apt update
sudo apt-get install terraform -y

# Verify
terraform version
```

### Linux (CentOS/RHEL)

```bash
# Install yum-config-manager
sudo yum install -y yum-utils

# Add HashiCorp repository
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo

# Install Terraform
sudo yum -y install terraform

# Verify
terraform version
```

### Verify Installation

```bash
terraform version
# Expected output:
# Terraform v1.6.6
# on linux_amd64
```

---

## ☁️ Step 2: Install Azure CLI

### Windows

```powershell
# Download and run MSI installer
$ProgressPreference = 'SilentlyContinue'
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi
Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'
Remove-Item .\AzureCLI.msi

# Verify (restart terminal first)
az version
```

### macOS

```bash
# Using Homebrew
brew update && brew install azure-cli

# Verify
az version
```

### Linux (Ubuntu/Debian)

```bash
# Install prerequisites
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Verify
az version
```

### Linux (CentOS/RHEL)

```bash
# Import Microsoft repository key
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc

# Add repository
sudo sh -c 'echo -e "[azure-cli]
name=Azure CLI
baseurl=https://packages.microsoft.com/yumrepos/azure-cli
enabled=1
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/azure-cli.repo'

# Install
sudo yum install azure-cli -y

# Verify
az version
```

---

## 🔐 Step 3: Configure Azure Authentication

### Method 1: Azure CLI Login (Development)

```bash
# Login to Azure
az login

# This will open browser for authentication
# After login, you'll see list of subscriptions

# List subscriptions
az account list --output table

# Set active subscription
az account set --subscription "YOUR_SUBSCRIPTION_ID"

# Verify current subscription
az account show --output table
```

### Method 2: Service Principal (Production)

#### Create Service Principal

```bash
# Get your subscription ID
SUBSCRIPTION_ID=$(az account show --query id --output tsv)

# Create service principal
az ad sp create-for-rbac \
  --name "terraform-sp-prod" \
  --role Contributor \
  --scopes /subscriptions/$SUBSCRIPTION_ID

# Output will look like:
# {
#   "appId": "00000000-0000-0000-0000-000000000000",
#   "displayName": "terraform-sp-prod",
#   "password": "your-client-secret",
#   "tenant": "00000000-0000-0000-0000-000000000000"
# }
```

#### Store Credentials Securely

**Option A: Environment Variables**

```bash
# Linux/macOS - Add to ~/.bashrc or ~/.zshrc
export ARM_SUBSCRIPTION_ID="00000000-0000-0000-0000-000000000000"
export ARM_TENANT_ID="00000000-0000-0000-0000-000000000000"
export ARM_CLIENT_ID="00000000-0000-0000-0000-000000000000"
export ARM_CLIENT_SECRET="your-client-secret"

# Windows PowerShell - Add to profile
$env:ARM_SUBSCRIPTION_ID="00000000-0000-0000-0000-000000000000"
$env:ARM_TENANT_ID="00000000-0000-0000-0000-000000000000"
$env:ARM_CLIENT_ID="00000000-0000-0000-0000-000000000000"
$env:ARM_CLIENT_SECRET="your-client-secret"
```

**Option B: Terraform Variables (Not Recommended for Secrets)**

```hcl
# terraform.tfvars (add to .gitignore!)
subscription_id = "00000000-0000-0000-0000-000000000000"
tenant_id       = "00000000-0000-0000-0000-000000000000"
client_id       = "00000000-0000-0000-0000-000000000000"
client_secret   = "your-client-secret"
```

**Option C: Azure Key Vault (Production Recommended)**

```bash
# Create Key Vault
az keyvault create \
  --name "kv-terraform-secrets" \
  --resource-group "rg-terraform" \
  --location "eastus"

# Store secrets
az keyvault secret set \
  --vault-name "kv-terraform-secrets" \
  --name "terraform-client-secret" \
  --value "your-client-secret"

# Retrieve in script
CLIENT_SECRET=$(az keyvault secret show \
  --vault-name "kv-terraform-secrets" \
  --name "terraform-client-secret" \
  --query value -o tsv)
```

---

## 💻 Step 4: Set Up Development Environment

### Install VS Code

1. Download from [code.visualstudio.com](https://code.visualstudio.com/)
2. Install for your platform

### Install VS Code Extensions

```bash
# Install from command line (or use Extensions panel in VS Code)
code --install-extension hashicorp.terraform
code --install-extension ms-azure-devops.azure-pipelines
code --install-extension ms-azuretools.vscode-azureresourcegroups
code --install-extension ms-azuretools.vscode-azurefunctions
code --install-extension ms-vscode.azurecli
code --install-extension esbenp.prettier-vscode
```

**Essential Extensions:**
- **HashiCorp Terraform**: Syntax highlighting, IntelliSense, formatting
- **Azure Tools**: Azure resource management
- **Azure CLI Tools**: Azure CLI snippets
- **GitLens**: Git integration
- **Prettier**: Code formatting

### Configure VS Code Settings

Create `.vscode/settings.json` in your workspace:

```json
{
  "terraform.languageServer": {
    "enable": true,
    "args": []
  },
  "terraform.experimentalFeatures": {
    "validateOnSave": true,
    "prefillRequiredFields": true
  },
  "files.associations": {
    "*.tf": "terraform",
    "*.tfvars": "terraform"
  },
  "editor.formatOnSave": true,
  "[terraform]": {
    "editor.defaultFormatter": "hashicorp.terraform",
    "editor.formatOnSave": true
  }
}
```

### Install Git

**Windows:**
```powershell
choco install git -y
```

**macOS:**
```bash
brew install git
```

**Linux:**
```bash
sudo apt-get install git -y  # Ubuntu/Debian
sudo yum install git -y       # CentOS/RHEL
```

**Configure Git:**
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

---

## 📁 Step 5: Create Your First Terraform Project

### Project Structure

```bash
# Create project directory
mkdir -p ~/terraform-projects/azure-getting-started
cd ~/terraform-projects/azure-getting-started

# Create directory structure
mkdir -p {modules,environments/dev,environments/prod}

# Create files
touch main.tf variables.tf outputs.tf providers.tf terraform.tfvars
touch .gitignore README.md
```

### Directory Structure

```
azure-getting-started/
├── .gitignore
├── README.md
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── terraform.tfvars
├── environments/
│   ├── dev/
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   └── prod/
│       ├── terraform.tfvars
│       └── backend.tf
└── modules/
    └── (reusable modules)
```

### Create .gitignore

```bash
cat > .gitignore << 'EOF'
# Local .terraform directories
**/.terraform/*

# .tfstate files
*.tfstate
*.tfstate.*

# Crash log files
crash.log
crash.*.log

# Exclude all .tfvars files, which are likely to contain sensitive data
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

# Ignore Mac .DS_Store files
.DS_Store

# Ignore sensitive files
*.pem
*.key
secrets.yml
EOF
```

### Create providers.tf

```hcl
terraform {
  required_version = ">= 1.6.0"
  
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.80"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.5"
    }
  }
}

provider "azurerm" {
  features {
    resource_group {
      prevent_deletion_if_contains_resources = true
    }
    
    key_vault {
      purge_soft_delete_on_destroy    = true
      recover_soft_deleted_key_vaults = true
    }
  }
  
  # Credentials from environment variables or Azure CLI
  # subscription_id = var.subscription_id  # Optional
  # tenant_id       = var.tenant_id        # Optional
  # client_id       = var.client_id        # Optional
  # client_secret   = var.client_secret    # Optional
}
```

### Create variables.tf

```hcl
variable "project_name" {
  description = "Name of the project"
  type        = string
  default     = "myapp"
}

variable "environment" {
  description = "Environment (dev, staging, prod)"
  type        = string
  default     = "dev"
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}

variable "tags" {
  description = "Tags to apply to all resources"
  type        = map(string)
  default = {
    ManagedBy   = "Terraform"
    Project     = "AzureTerraform"
    Environment = "dev"
  }
}
```

### Create main.tf

```hcl
# Resource Group
resource "azurerm_resource_group" "main" {
  name     = "rg-${var.project_name}-${var.environment}"
  location = var.location
  tags     = var.tags
}

# Storage Account for testing
resource "azurerm_storage_account" "main" {
  name                     = "st${var.project_name}${var.environment}"
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  
  tags = var.tags
}
```

### Create outputs.tf

```hcl
output "resource_group_name" {
  description = "Name of the resource group"
  value       = azurerm_resource_group.main.name
}

output "resource_group_id" {
  description = "ID of the resource group"
  value       = azurerm_resource_group.main.id
}

output "storage_account_name" {
  description = "Name of the storage account"
  value       = azurerm_storage_account.main.name
}

output "storage_account_primary_endpoint" {
  description = "Primary blob endpoint"
  value       = azurerm_storage_account.main.primary_blob_endpoint
}
```

### Create terraform.tfvars

```hcl
project_name = "myapp"
environment  = "dev"
location     = "eastus"

tags = {
  ManagedBy   = "Terraform"
  Project     = "AzureTerraform"
  Environment = "dev"
  Owner       = "your.email@example.com"
  CostCenter  = "Engineering"
}
```

---

## 🚀 Step 6: Test Your Setup

### Initialize Terraform

```bash
cd ~/terraform-projects/azure-getting-started

# Initialize Terraform
terraform init

# Expected output:
# Initializing the backend...
# Initializing provider plugins...
# - Finding hashicorp/azurerm versions matching "~> 3.80"...
# - Installing hashicorp/azurerm v3.80.0...
# Terraform has been successfully initialized!
```

### Validate Configuration

```bash
# Validate syntax
terraform validate

# Expected output:
# Success! The configuration is valid.
```

### Format Code

```bash
# Format all .tf files
terraform fmt -recursive

# Check if files need formatting
terraform fmt -check
```

### Plan Infrastructure

```bash
# Create execution plan
terraform plan

# Save plan to file
terraform plan -out=tfplan

# Review what will be created:
# - Resource group
# - Storage account
```

### Apply Configuration

```bash
# Apply changes
terraform apply

# Or apply saved plan
terraform apply tfplan

# Type 'yes' when prompted

# Expected output:
# Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

### Verify in Azure Portal

1. Open [portal.azure.com](https://portal.azure.com)
2. Navigate to Resource Groups
3. Find `rg-myapp-dev`
4. Verify storage account exists

### Verify with Azure CLI

```bash
# List resource groups
az group list --query "[?starts_with(name, 'rg-myapp')].{Name:name, Location:location}" -o table

# List resources in group
az resource list -g rg-myapp-dev -o table

# Get storage account details
az storage account show -n stmyappdev -g rg-myapp-dev -o table
```

### Clean Up

```bash
# Destroy resources
terraform destroy

# Type 'yes' when prompted

# Verify deletion
az group list --query "[?starts_with(name, 'rg-myapp')]" -o table
```

---

## 🗄️ Step 7: Configure Remote State (Production Setup)

### Why Remote State?

- **Collaboration**: Share state with team
- **Security**: Encrypted storage
- **Locking**: Prevent concurrent modifications
- **Backup**: Automatic versioning

### Create Azure Storage for State

```bash
# Variables
RESOURCE_GROUP_NAME="rg-terraform-state"
STORAGE_ACCOUNT_NAME="sttfstate$(date +%s)"
CONTAINER_NAME="tfstate"
LOCATION="eastus"

# Create resource group
az group create \
  --name $RESOURCE_GROUP_NAME \
  --location $LOCATION

# Create storage account
az storage account create \
  --name $STORAGE_ACCOUNT_NAME \
  --resource-group $RESOURCE_GROUP_NAME \
  --location $LOCATION \
  --sku Standard_LRS \
  --encryption-services blob \
  --https-only true \
  --min-tls-version TLS1_2

# Enable versioning
az storage account blob-service-properties update \
  --account-name $STORAGE_ACCOUNT_NAME \
  --enable-versioning true

# Get account key
ACCOUNT_KEY=$(az storage account keys list \
  --resource-group $RESOURCE_GROUP_NAME \
  --account-name $STORAGE_ACCOUNT_NAME \
  --query '[0].value' -o tsv)

# Create container
az storage container create \
  --name $CONTAINER_NAME \
  --account-name $STORAGE_ACCOUNT_NAME \
  --account-key $ACCOUNT_KEY

echo "Storage Account: $STORAGE_ACCOUNT_NAME"
echo "Container: $CONTAINER_NAME"
```

### Configure Backend

Create `backend.tf`:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "sttfstate1234567890"  # Your storage account name
    container_name       = "tfstate"
    key                  = "dev/terraform.tfstate"
    use_azuread_auth     = true  # Use Azure AD authentication
  }
}
```

### Initialize with Backend

```bash
# Initialize with backend
terraform init

# Migrate existing state
terraform init -migrate-state

# Verify state is in Azure
az storage blob list \
  --account-name $STORAGE_ACCOUNT_NAME \
  --container-name tfstate \
  --output table
```

### Lock State with Azure Storage

Backend automatically provides state locking using Azure Blob Leases.

---

## 🔧 Troubleshooting Common Issues

### Issue 1: Terraform Command Not Found

**Solution:**
```bash
# Verify PATH
echo $PATH  # Linux/macOS
echo $env:Path  # Windows PowerShell

# Reinstall or add to PATH
```

### Issue 2: Azure CLI Login Fails

**Solution:**
```bash
# Clear cache
az account clear

# Login with device code
az login --use-device-code

# Check tenant
az account show
```

### Issue 3: Provider Initialization Fails

**Solution:**
```bash
# Clear provider cache
rm -rf .terraform/

# Re-initialize
terraform init -upgrade
```

### Issue 4: Permission Denied Errors

**Solution:**
```bash
# Check current role
az role assignment list --assignee $(az account show --query user.name -o tsv) -o table

# Assign Contributor role if needed
az role assignment create \
  --assignee $(az account show --query user.name -o tsv) \
  --role Contributor
```

### Issue 5: State Lock Errors

**Solution:**
```bash
# Force unlock (use carefully!)
terraform force-unlock LOCK_ID

# Check blob lease in Azure Portal
# Navigate to Storage Account > Containers > tfstate
```

---

## ✅ Environment Setup Checklist

```
□ Terraform installed and verified (terraform version)
□ Azure CLI installed and verified (az version)
□ Azure account created and logged in (az login)
□ Subscription selected (az account set)
□ Service Principal created (for production)
□ VS Code installed with extensions
□ Git installed and configured
□ Project structure created
□ First Terraform configuration created
□ Test deployment successful
□ Remote state configured (optional)
□ Team members have access (if applicable)
```

---

## 💡 Important Points to Remember

### ✅ Best Practices

1. **Always use version control** (Git)
2. **Never commit secrets** (.gitignore)
3. **Use remote state for teams**
4. **Enable state locking**
5. **Use service principals in production**
6. **Keep Terraform and providers updated**
7. **Format code consistently** (terraform fmt)
8. **Validate before applying** (terraform validate)
9. **Review plans carefully** (terraform plan)
10. **Tag all resources**

### ⚠️ Common Mistakes to Avoid

1. ❌ Committing .tfstate files to Git
2. ❌ Committing terraform.tfvars with secrets
3. ❌ Not using .gitignore
4. ❌ Running terraform without planning first
5. ❌ Not backing up state files
6. ❌ Using outdated provider versions
7. ❌ Hardcoding sensitive values
8. ❌ Not using consistent naming
9. ❌ Skipping terraform validate
10. ❌ Not testing in dev first

---

## 🎯 Next Steps

You're now ready to start building Azure infrastructure! Continue to:

- **[Module 2: Core Concepts](../Module-02-Core-Concepts/05-HCL-Deep-Dive.md)**: Learn HCL syntax in depth
- **[Module 3: Basic Resources](../Module-03-Basic-Resources/10-Resource-Groups.md)**: Create your first resources
- **[Lab 1: Basic Infrastructure](../Labs/Lab-01-Basic-Setup.md)**: Hands-on practice

---

## 📚 Additional Resources

- [Terraform Azure Provider Documentation](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Azure CLI Documentation](https://docs.microsoft.com/en-us/cli/azure/)
- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [Azure Architecture Center](https://docs.microsoft.com/en-us/azure/architecture/)

[← Previous: Azure Fundamentals](./03-Azure-Fundamentals.md) | [Next: HCL Deep Dive →](../Module-02-Core-Concepts/05-HCL-Deep-Dive.md)
