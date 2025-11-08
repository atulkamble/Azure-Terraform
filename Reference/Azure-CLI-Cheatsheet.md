# Azure CLI Cheatsheet - Complete Reference

## 🔐 Authentication & Account Management

### Login and Authentication
```bash
# Interactive login
az login

# Login with service principal
az login --service-principal -u <app-id> -p <password-or-cert> --tenant <tenant-id>

# Login with managed identity
az login --identity

# Show current account
az account show

# List all subscriptions
az account list --output table

# Set active subscription
az account set --subscription "Subscription Name"

# Show current subscription
az account show --query name -o tsv

# Logout
az logout
```

### Service Principal Management
```bash
# Create service principal
az ad sp create-for-rbac --name "TerraformSP" --role Contributor

# Create SP with specific scope
az ad sp create-for-rbac \
  --name "TerraformSP" \
  --role Contributor \
  --scopes /subscriptions/{subscription-id}

# List service principals
az ad sp list --display-name "TerraformSP"

# Delete service principal
az ad sp delete --id <object-id>

# Reset credentials
az ad sp credential reset --name <app-id>
```

---

## 📦 Resource Groups

```bash
# Create resource group
az group create --name myResourceGroup --location eastus

# List all resource groups
az group list --output table

# Show resource group details
az group show --name myResourceGroup

# Delete resource group
az group delete --name myResourceGroup --yes --no-wait

# List resources in a group
az resource list --resource-group myResourceGroup --output table

# Export resource group template
az group export --name myResourceGroup --output json > template.json

# Check if resource group exists
az group exists --name myResourceGroup
```

---

## 🌐 Virtual Networks

### VNet Operations
```bash
# Create virtual network
az network vnet create \
  --resource-group myResourceGroup \
  --name myVNet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name mySubnet \
  --subnet-prefix 10.0.1.0/24

# List virtual networks
az network vnet list --output table

# Show VNet details
az network vnet show --resource-group myResourceGroup --name myVNet

# Update VNet
az network vnet update \
  --resource-group myResourceGroup \
  --name myVNet \
  --dns-servers 10.0.0.4 10.0.0.5

# Delete VNet
az network vnet delete --resource-group myResourceGroup --name myVNet
```

### Subnet Operations
```bash
# Create subnet
az network vnet subnet create \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name mySubnet \
  --address-prefix 10.0.2.0/24

# List subnets
az network vnet subnet list --resource-group myResourceGroup --vnet-name myVNet --output table

# Update subnet
az network vnet subnet update \
  --resource-group myResourceGroup \
  --vnet-name myVNet \
  --name mySubnet \
  --network-security-group myNSG

# Delete subnet
az network vnet subnet delete --resource-group myResourceGroup --vnet-name myVNet --name mySubnet
```

### Network Security Groups
```bash
# Create NSG
az network nsg create --resource-group myResourceGroup --name myNSG

# Create NSG rule
az network nsg rule create \
  --resource-group myResourceGroup \
  --nsg-name myNSG \
  --name AllowSSH \
  --priority 1000 \
  --source-address-prefixes '*' \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 22 \
  --access Allow \
  --protocol Tcp

# List NSG rules
az network nsg rule list --resource-group myResourceGroup --nsg-name myNSG --output table

# Delete NSG
az network nsg delete --resource-group myResourceGroup --name myNSG
```

---

## 💻 Virtual Machines

### VM Creation and Management
```bash
# Create Linux VM
az vm create \
  --resource-group myResourceGroup \
  --name myVM \
  --image UbuntuLTS \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys

# Create Windows VM
az vm create \
  --resource-group myResourceGroup \
  --name myWindowsVM \
  --image Win2019Datacenter \
  --admin-username azureuser \
  --admin-password MyPassword123!

# List VMs
az vm list --output table

# Show VM details
az vm show --resource-group myResourceGroup --name myVM

# Get VM IP address
az vm list-ip-addresses --resource-group myResourceGroup --name myVM --output table

# Start VM
az vm start --resource-group myResourceGroup --name myVM

# Stop VM
az vm stop --resource-group myResourceGroup --name myVM

# Restart VM
az vm restart --resource-group myResourceGroup --name myVM

# Deallocate VM (stop billing)
az vm deallocate --resource-group myResourceGroup --name myVM

# Delete VM
az vm delete --resource-group myResourceGroup --name myVM --yes

# List available VM sizes
az vm list-sizes --location eastus --output table

# List available VM images
az vm image list --output table
az vm image list --publisher Canonical --offer UbuntuServer --all --output table
```

### VM Extensions
```bash
# Install extension
az vm extension set \
  --resource-group myResourceGroup \
  --vm-name myVM \
  --name customScript \
  --publisher Microsoft.Azure.Extensions \
  --settings '{"fileUris": ["https://example.com/script.sh"],"commandToExecute": "./script.sh"}'

# List extensions
az vm extension list --resource-group myResourceGroup --vm-name myVM --output table

# Delete extension
az vm extension delete --resource-group myResourceGroup --vm-name myVM --name customScript
```

---

## 💾 Storage Accounts

### Storage Account Operations
```bash
# Create storage account
az storage account create \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2

# List storage accounts
az storage account list --output table

# Show storage account
az storage account show --name mystorageaccount --resource-group myResourceGroup

# Get connection string
az storage account show-connection-string \
  --name mystorageaccount \
  --resource-group myResourceGroup

# Get account keys
az storage account keys list \
  --account-name mystorageaccount \
  --resource-group myResourceGroup

# Update storage account
az storage account update \
  --name mystorageaccount \
  --resource-group myResourceGroup \
  --access-tier Hot

# Delete storage account
az storage account delete \
  --name mystorageaccount \
  --resource-group myResourceGroup --yes
```

### Blob Operations
```bash
# Create container
az storage container create \
  --name mycontainer \
  --account-name mystorageaccount

# List containers
az storage container list --account-name mystorageaccount --output table

# Upload blob
az storage blob upload \
  --container-name mycontainer \
  --name myblob \
  --file ./local-file.txt \
  --account-name mystorageaccount

# Download blob
az storage blob download \
  --container-name mycontainer \
  --name myblob \
  --file ./downloaded-file.txt \
  --account-name mystorageaccount

# List blobs
az storage blob list \
  --container-name mycontainer \
  --account-name mystorageaccount \
  --output table

# Delete blob
az storage blob delete \
  --container-name mycontainer \
  --name myblob \
  --account-name mystorageaccount

# Generate SAS token
az storage blob generate-sas \
  --container-name mycontainer \
  --name myblob \
  --account-name mystorageaccount \
  --permissions r \
  --expiry 2025-12-31T23:59:59Z
```

---

## 🌍 App Service

### App Service Plan
```bash
# Create app service plan
az appservice plan create \
  --name myAppServicePlan \
  --resource-group myResourceGroup \
  --sku B1 \
  --is-linux

# List app service plans
az appservice plan list --output table

# Show app service plan
az appservice plan show --name myAppServicePlan --resource-group myResourceGroup

# Scale app service plan
az appservice plan update \
  --name myAppServicePlan \
  --resource-group myResourceGroup \
  --sku P1V2

# Delete app service plan
az appservice plan delete --name myAppServicePlan --resource-group myResourceGroup --yes
```

### Web App Operations
```bash
# Create web app
az webapp create \
  --name myWebApp \
  --resource-group myResourceGroup \
  --plan myAppServicePlan \
  --runtime "NODE|14-lts"

# List web apps
az webapp list --output table

# Show web app
az webapp show --name myWebApp --resource-group myResourceGroup

# Start web app
az webapp start --name myWebApp --resource-group myResourceGroup

# Stop web app
az webapp stop --name myWebApp --resource-group myResourceGroup

# Restart web app
az webapp restart --name myWebApp --resource-group myResourceGroup

# Delete web app
az webapp delete --name myWebApp --resource-group myResourceGroup

# Deploy from GitHub
az webapp deployment source config \
  --name myWebApp \
  --resource-group myResourceGroup \
  --repo-url https://github.com/user/repo \
  --branch main \
  --manual-integration

# Set app settings
az webapp config appsettings set \
  --name myWebApp \
  --resource-group myResourceGroup \
  --settings KEY1=VALUE1 KEY2=VALUE2

# View logs
az webapp log tail --name myWebApp --resource-group myResourceGroup
```

---

## 🗄️ SQL Database

### SQL Server Operations
```bash
# Create SQL server
az sql server create \
  --name mysqlserver \
  --resource-group myResourceGroup \
  --location eastus \
  --admin-user sqladmin \
  --admin-password MyPassword123!

# List SQL servers
az sql server list --output table

# Show SQL server
az sql server show --name mysqlserver --resource-group myResourceGroup

# Update firewall rule
az sql server firewall-rule create \
  --resource-group myResourceGroup \
  --server mysqlserver \
  --name AllowAll \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 255.255.255.255

# List firewall rules
az sql server firewall-rule list --resource-group myResourceGroup --server mysqlserver --output table

# Delete SQL server
az sql server delete --name mysqlserver --resource-group myResourceGroup --yes
```

### SQL Database Operations
```bash
# Create database
az sql db create \
  --resource-group myResourceGroup \
  --server mysqlserver \
  --name mydatabase \
  --service-objective S0

# List databases
az sql db list --resource-group myResourceGroup --server mysqlserver --output table

# Show database
az sql db show --resource-group myResourceGroup --server mysqlserver --name mydatabase

# Update database tier
az sql db update \
  --resource-group myResourceGroup \
  --server mysqlserver \
  --name mydatabase \
  --service-objective S1

# Delete database
az sql db delete --resource-group myResourceGroup --server mysqlserver --name mydatabase --yes
```

---

## 🔐 Key Vault

```bash
# Create key vault
az keyvault create \
  --name mykeyvault \
  --resource-group myResourceGroup \
  --location eastus

# List key vaults
az keyvault list --output table

# Set secret
az keyvault secret set \
  --vault-name mykeyvault \
  --name MySecret \
  --value MySecretValue

# Get secret
az keyvault secret show \
  --vault-name mykeyvault \
  --name MySecret

# List secrets
az keyvault secret list --vault-name mykeyvault --output table

# Delete secret
az keyvault secret delete --vault-name mykeyvault --name MySecret

# Set access policy
az keyvault set-policy \
  --name mykeyvault \
  --object-id <object-id> \
  --secret-permissions get list set delete

# Delete key vault
az keyvault delete --name mykeyvault --resource-group myResourceGroup
```

---

## ☸️ Azure Kubernetes Service (AKS)

```bash
# Create AKS cluster
az aks create \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 2 \
  --node-vm-size Standard_B2s \
  --generate-ssh-keys

# List AKS clusters
az aks list --output table

# Show AKS cluster
az aks show --resource-group myResourceGroup --name myAKSCluster

# Get credentials
az aks get-credentials --resource-group myResourceGroup --name myAKSCluster

# Scale cluster
az aks scale \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --node-count 3

# Upgrade cluster
az aks upgrade \
  --resource-group myResourceGroup \
  --name myAKSCluster \
  --kubernetes-version 1.25.0

# Stop cluster
az aks stop --resource-group myResourceGroup --name myAKSCluster

# Start cluster
az aks start --resource-group myResourceGroup --name myAKSCluster

# Delete cluster
az aks delete --resource-group myResourceGroup --name myAKSCluster --yes
```

---

## 📊 Monitor & Diagnostics

```bash
# Enable diagnostic settings
az monitor diagnostic-settings create \
  --resource <resource-id> \
  --name myDiagnostics \
  --workspace <log-analytics-workspace-id> \
  --logs '[{"category": "AllLogs","enabled": true}]'

# View activity log
az monitor activity-log list --output table

# Create alert rule
az monitor metrics alert create \
  --name myAlert \
  --resource-group myResourceGroup \
  --scopes <resource-id> \
  --condition "avg Percentage CPU > 80" \
  --description "Alert when CPU exceeds 80%"

# List alert rules
az monitor metrics alert list --output table
```

---

## 🏷️ Tags Management

```bash
# Add tags to resource
az resource tag \
  --tags Environment=Production Project=MyApp \
  --resource-group myResourceGroup \
  --name myResource \
  --resource-type Microsoft.Compute/virtualMachines

# List resources by tag
az resource list --tag Environment=Production --output table

# Remove tag
az resource update \
  --remove tags.Environment \
  --resource-group myResourceGroup \
  --name myResource \
  --resource-type Microsoft.Compute/virtualMachines
```

---

## 🔍 Query and Filtering

```bash
# JMESPath queries
az vm list --query "[].{Name:name, Location:location}" --output table

# Filter by location
az vm list --query "[?location=='eastus']" --output table

# Get specific property
az vm show --resource-group myRG --name myVM --query "id" -o tsv

# Multiple filters
az resource list \
  --query "[?type=='Microsoft.Compute/virtualMachines' && location=='eastus'].{Name:name, Type:type}" \
  --output table
```

---

## ⚙️ Configuration

```bash
# Set default resource group
az configure --defaults group=myResourceGroup

# Set default location
az configure --defaults location=eastus

# Set output format
az configure --defaults output=table

# View configuration
az configure --list-defaults

# Clear defaults
az configure --defaults group='' location=''
```

---

## 🚀 Useful One-Liners

```bash
# Get all VM names
az vm list --query "[].name" -o tsv

# Get all running VMs
az vm list -d --query "[?powerState=='VM running'].name" -o tsv

# Count resources by type
az resource list --query "length([?type=='Microsoft.Compute/virtualMachines'])"

# Export all resources in subscription
az resource list --output json > all-resources.json

# Get subscription ID
az account show --query id -o tsv

# Get tenant ID
az account show --query tenantId -o tsv

# List all locations
az account list-locations --query "[].name" -o tsv
```

---

## 🐛 Troubleshooting Commands

```bash
# Enable debug logging
az <command> --debug

# Verbose output
az <command> --verbose

# Get CLI version
az version

# Update CLI
az upgrade

# Clear cache
az cache delete

# Check extension version
az extension list --output table

# Install extension
az extension add --name <extension-name>

# Update extension
az extension update --name <extension-name>
```
