# Azure Services Complete Reference for Terraform

## 📋 Table of Contents
- [Compute Services](#compute-services)
- [Networking Services](#networking-services)
- [Storage Services](#storage-services)
- [Database Services](#database-services)
- [Container Services](#container-services)
- [Security & Identity](#security--identity)
- [Monitoring & Management](#monitoring--management)
- [Integration Services](#integration-services)
- [AI & ML Services](#ai--ml-services)

---

## 🖥️ Compute Services

### 1. Virtual Machines (VMs)
**Resource:** `azurerm_linux_virtual_machine`, `azurerm_windows_virtual_machine`

```hcl
resource "azurerm_linux_virtual_machine" "example" {
  name                = "example-vm"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  size                = "Standard_B2s"
  admin_username      = "adminuser"
  
  network_interface_ids = [
    azurerm_network_interface.example.id,
  ]
  
  admin_ssh_key {
    username   = "adminuser"
    public_key = file("~/.ssh/id_rsa.pub")
  }
  
  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }
  
  source_image_reference {
    publisher = "Canonical"
    offer     = "UbuntuServer"
    sku       = "18.04-LTS"
    version   = "latest"
  }
}
```

**Common VM Sizes:**
- **B-Series**: Burstable (Dev/Test) - B1s, B2s, B2ms
- **D-Series**: General Purpose - D2s_v3, D4s_v3
- **E-Series**: Memory Optimized - E2s_v3, E4s_v3
- **F-Series**: Compute Optimized - F2s_v2, F4s_v2

### 2. Virtual Machine Scale Sets (VMSS)
**Resource:** `azurerm_linux_virtual_machine_scale_set`

```hcl
resource "azurerm_linux_virtual_machine_scale_set" "example" {
  name                = "example-vmss"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  sku                 = "Standard_F2"
  instances           = 2
  admin_username      = "adminuser"
  
  admin_ssh_key {
    username   = "adminuser"
    public_key = file("~/.ssh/id_rsa.pub")
  }
  
  source_image_reference {
    publisher = "Canonical"
    offer     = "UbuntuServer"
    sku       = "18.04-LTS"
    version   = "latest"
  }
  
  os_disk {
    storage_account_type = "Standard_LRS"
    caching              = "ReadWrite"
  }
  
  network_interface {
    name    = "example"
    primary = true
    
    ip_configuration {
      name      = "internal"
      primary   = true
      subnet_id = azurerm_subnet.example.id
    }
  }
}
```

### 3. App Service (Web Apps)
**Resource:** `azurerm_linux_web_app`, `azurerm_windows_web_app`

```hcl
resource "azurerm_service_plan" "example" {
  name                = "example-plan"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  os_type             = "Linux"
  sku_name            = "B1"
}

resource "azurerm_linux_web_app" "example" {
  name                = "example-app"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_service_plan.example.location
  service_plan_id     = azurerm_service_plan.example.id
  
  site_config {
    application_stack {
      node_version = "18-lts"
    }
  }
  
  app_settings = {
    "WEBSITE_NODE_DEFAULT_VERSION" = "18-lts"
  }
}
```

**App Service SKUs:**
- **Free/Shared**: F1, D1
- **Basic**: B1, B2, B3
- **Standard**: S1, S2, S3
- **Premium**: P1v2, P2v2, P3v2
- **Isolated**: I1, I2, I3

### 4. Azure Functions
**Resource:** `azurerm_linux_function_app`

```hcl
resource "azurerm_storage_account" "example" {
  name                     = "examplestorageacct"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

resource "azurerm_service_plan" "example" {
  name                = "example-function-plan"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  os_type             = "Linux"
  sku_name            = "Y1"  # Consumption plan
}

resource "azurerm_linux_function_app" "example" {
  name                       = "example-function"
  resource_group_name        = azurerm_resource_group.example.name
  location                   = azurerm_resource_group.example.location
  storage_account_name       = azurerm_storage_account.example.name
  storage_account_access_key = azurerm_storage_account.example.primary_access_key
  service_plan_id            = azurerm_service_plan.example.id
  
  site_config {
    application_stack {
      node_version = "18"
    }
  }
}
```

### 5. Azure Batch
**Resource:** `azurerm_batch_account`, `azurerm_batch_pool`

```hcl
resource "azurerm_batch_account" "example" {
  name                = "examplebatchacct"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  pool_allocation_mode = "BatchService"
  
  storage_account_id = azurerm_storage_account.example.id
}
```

---

## 🌐 Networking Services

### 1. Virtual Network (VNet)
**Resource:** `azurerm_virtual_network`

```hcl
resource "azurerm_virtual_network" "example" {
  name                = "example-vnet"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  address_space       = ["10.0.0.0/16"]
  
  dns_servers = ["10.0.0.4", "10.0.0.5"]
  
  tags = {
    environment = "Production"
  }
}
```

### 2. Subnet
**Resource:** `azurerm_subnet`

```hcl
resource "azurerm_subnet" "example" {
  name                 = "example-subnet"
  resource_group_name  = azurerm_resource_group.example.name
  virtual_network_name = azurerm_virtual_network.example.name
  address_prefixes     = ["10.0.1.0/24"]
  
  # Service endpoints
  service_endpoints = ["Microsoft.Sql", "Microsoft.Storage"]
}
```

### 3. Network Security Group (NSG)
**Resource:** `azurerm_network_security_group`

```hcl
resource "azurerm_network_security_group" "example" {
  name                = "example-nsg"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  
  security_rule {
    name                       = "AllowSSH"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
  
  security_rule {
    name                       = "AllowHTTP"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "80"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}
```

### 4. Load Balancer
**Resource:** `azurerm_lb`

```hcl
resource "azurerm_public_ip" "example" {
  name                = "example-pip"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_lb" "example" {
  name                = "example-lb"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  sku                 = "Standard"
  
  frontend_ip_configuration {
    name                 = "PublicIPAddress"
    public_ip_address_id = azurerm_public_ip.example.id
  }
}

resource "azurerm_lb_backend_address_pool" "example" {
  loadbalancer_id = azurerm_lb.example.id
  name            = "BackEndAddressPool"
}

resource "azurerm_lb_probe" "example" {
  loadbalancer_id = azurerm_lb.example.id
  name            = "http-probe"
  protocol        = "Http"
  port            = 80
  request_path    = "/health"
}
```

### 5. Application Gateway
**Resource:** `azurerm_application_gateway`

```hcl
resource "azurerm_application_gateway" "example" {
  name                = "example-appgateway"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  
  sku {
    name     = "Standard_v2"
    tier     = "Standard_v2"
    capacity = 2
  }
  
  gateway_ip_configuration {
    name      = "gateway-ip-config"
    subnet_id = azurerm_subnet.gateway.id
  }
  
  frontend_port {
    name = "frontend-port"
    port = 80
  }
  
  frontend_ip_configuration {
    name                 = "frontend-ip"
    public_ip_address_id = azurerm_public_ip.example.id
  }
  
  backend_address_pool {
    name = "backend-pool"
  }
  
  backend_http_settings {
    name                  = "http-settings"
    cookie_based_affinity = "Disabled"
    port                  = 80
    protocol              = "Http"
    request_timeout       = 60
  }
  
  http_listener {
    name                           = "listener"
    frontend_ip_configuration_name = "frontend-ip"
    frontend_port_name             = "frontend-port"
    protocol                       = "Http"
  }
  
  request_routing_rule {
    name                       = "routing-rule"
    rule_type                  = "Basic"
    http_listener_name         = "listener"
    backend_address_pool_name  = "backend-pool"
    backend_http_settings_name = "http-settings"
    priority                   = 1
  }
}
```

### 6. VPN Gateway
**Resource:** `azurerm_virtual_network_gateway`

```hcl
resource "azurerm_virtual_network_gateway" "example" {
  name                = "example-vpn-gateway"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  
  type     = "Vpn"
  vpn_type = "RouteBased"
  
  active_active = false
  enable_bgp    = false
  sku           = "VpnGw1"
  
  ip_configuration {
    name                          = "vnetGatewayConfig"
    public_ip_address_id          = azurerm_public_ip.example.id
    private_ip_address_allocation = "Dynamic"
    subnet_id                     = azurerm_subnet.gateway.id
  }
}
```

### 7. Azure Firewall
**Resource:** `azurerm_firewall`

```hcl
resource "azurerm_firewall" "example" {
  name                = "example-firewall"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  sku_name            = "AZFW_VNet"
  sku_tier            = "Standard"
  
  ip_configuration {
    name                 = "configuration"
    subnet_id            = azurerm_subnet.firewall.id
    public_ip_address_id = azurerm_public_ip.example.id
  }
}
```

### 8. Traffic Manager
**Resource:** `azurerm_traffic_manager_profile`

```hcl
resource "azurerm_traffic_manager_profile" "example" {
  name                   = "example-trafficmanager"
  resource_group_name    = azurerm_resource_group.example.name
  traffic_routing_method = "Weighted"
  
  dns_config {
    relative_name = "example-tm"
    ttl           = 100
  }
  
  monitor_config {
    protocol                     = "HTTPS"
    port                         = 443
    path                         = "/health"
    interval_in_seconds          = 30
    timeout_in_seconds           = 10
    tolerated_number_of_failures = 3
  }
}
```

---

## 💾 Storage Services

### 1. Storage Account
**Resource:** `azurerm_storage_account`

```hcl
resource "azurerm_storage_account" "example" {
  name                     = "examplestorageacct"
  resource_group_name      = azurerm_resource_group.example.name
  location                 = azurerm_resource_group.example.location
  account_tier             = "Standard"
  account_replication_type = "GRS"
  account_kind             = "StorageV2"
  
  blob_properties {
    versioning_enabled = true
    
    delete_retention_policy {
      days = 7
    }
  }
  
  network_rules {
    default_action             = "Deny"
    ip_rules                   = ["100.0.0.1"]
    virtual_network_subnet_ids = [azurerm_subnet.example.id]
  }
}
```

**Account Tiers:**
- **Standard**: HDD-based, lower cost
- **Premium**: SSD-based, higher performance

**Replication Types:**
- **LRS**: Locally Redundant Storage
- **GRS**: Geo-Redundant Storage
- **ZRS**: Zone-Redundant Storage
- **GZRS**: Geo-Zone-Redundant Storage

### 2. Blob Container
**Resource:** `azurerm_storage_container`

```hcl
resource "azurerm_storage_container" "example" {
  name                  = "content"
  storage_account_name  = azurerm_storage_account.example.name
  container_access_type = "private"
}
```

### 3. File Share
**Resource:** `azurerm_storage_share`

```hcl
resource "azurerm_storage_share" "example" {
  name                 = "sharename"
  storage_account_name = azurerm_storage_account.example.name
  quota                = 50
  
  metadata = {
    environment = "production"
  }
}
```

### 4. Managed Disk
**Resource:** `azurerm_managed_disk`

```hcl
resource "azurerm_managed_disk" "example" {
  name                 = "example-disk"
  location             = azurerm_resource_group.example.location
  resource_group_name  = azurerm_resource_group.example.name
  storage_account_type = "Premium_LRS"
  create_option        = "Empty"
  disk_size_gb         = 128
}
```

---

## 🗄️ Database Services

### 1. Azure SQL Database
**Resource:** `azurerm_mssql_server`, `azurerm_mssql_database`

```hcl
resource "azurerm_mssql_server" "example" {
  name                         = "example-sqlserver"
  resource_group_name          = azurerm_resource_group.example.name
  location                     = azurerm_resource_group.example.location
  version                      = "12.0"
  administrator_login          = "sqladmin"
  administrator_login_password = "ComplexPassword123!"
  
  azuread_administrator {
    login_username = "AzureAD Admin"
    object_id      = "00000000-0000-0000-0000-000000000000"
  }
}

resource "azurerm_mssql_database" "example" {
  name      = "example-db"
  server_id = azurerm_mssql_server.example.id
  sku_name  = "S0"
  
  max_size_gb = 10
  
  tags = {
    environment = "production"
  }
}
```

### 2. Azure Database for MySQL
**Resource:** `azurerm_mysql_flexible_server`

```hcl
resource "azurerm_mysql_flexible_server" "example" {
  name                   = "example-mysql"
  resource_group_name    = azurerm_resource_group.example.name
  location               = azurerm_resource_group.example.location
  administrator_login    = "mysqladmin"
  administrator_password = "ComplexPassword123!"
  sku_name               = "B_Standard_B1s"
  version                = "8.0.21"
  
  storage {
    size_gb = 20
  }
}
```

### 3. Azure Database for PostgreSQL
**Resource:** `azurerm_postgresql_flexible_server`

```hcl
resource "azurerm_postgresql_flexible_server" "example" {
  name                   = "example-postgres"
  resource_group_name    = azurerm_resource_group.example.name
  location               = azurerm_resource_group.example.location
  version                = "13"
  administrator_login    = "psqladmin"
  administrator_password = "ComplexPassword123!"
  sku_name               = "B_Standard_B1ms"
  storage_mb             = 32768
}
```

### 4. Cosmos DB
**Resource:** `azurerm_cosmosdb_account`

```hcl
resource "azurerm_cosmosdb_account" "example" {
  name                = "example-cosmos"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  offer_type          = "Standard"
  kind                = "GlobalDocumentDB"
  
  consistency_policy {
    consistency_level = "Session"
  }
  
  geo_location {
    location          = azurerm_resource_group.example.location
    failover_priority = 0
  }
}
```

### 5. Azure Cache for Redis
**Resource:** `azurerm_redis_cache`

```hcl
resource "azurerm_redis_cache" "example" {
  name                = "example-redis"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  capacity            = 2
  family              = "C"
  sku_name            = "Standard"
  enable_non_ssl_port = false
  minimum_tls_version = "1.2"
  
  redis_configuration {
    maxmemory_policy = "allkeys-lru"
  }
}
```

---

## 📦 Container Services

### 1. Azure Kubernetes Service (AKS)
**Resource:** `azurerm_kubernetes_cluster`

```hcl
resource "azurerm_kubernetes_cluster" "example" {
  name                = "example-aks"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  dns_prefix          = "exampleaks"
  
  default_node_pool {
    name       = "default"
    node_count = 2
    vm_size    = "Standard_D2_v2"
  }
  
  identity {
    type = "SystemAssigned"
  }
  
  network_profile {
    network_plugin    = "azure"
    load_balancer_sku = "standard"
  }
}
```

### 2. Container Registry (ACR)
**Resource:** `azurerm_container_registry`

```hcl
resource "azurerm_container_registry" "example" {
  name                = "exampleacr"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  sku                 = "Premium"
  admin_enabled       = false
  
  georeplications {
    location = "West US"
    tags     = {}
  }
}
```

### 3. Container Instances
**Resource:** `azurerm_container_group`

```hcl
resource "azurerm_container_group" "example" {
  name                = "example-containergroup"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  os_type             = "Linux"
  
  container {
    name   = "hello-world"
    image  = "mcr.microsoft.com/azuredocs/aci-helloworld:latest"
    cpu    = "0.5"
    memory = "1.5"
    
    ports {
      port     = 80
      protocol = "TCP"
    }
  }
  
  ip_address_type = "Public"
}
```

---

## 🔐 Security & Identity

### 1. Key Vault
**Resource:** `azurerm_key_vault`

```hcl
data "azurerm_client_config" "current" {}

resource "azurerm_key_vault" "example" {
  name                = "example-keyvault"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
  tenant_id           = data.azurerm_client_config.current.tenant_id
  sku_name            = "standard"
  
  soft_delete_retention_days = 7
  purge_protection_enabled   = true
  
  access_policy {
    tenant_id = data.azurerm_client_config.current.tenant_id
    object_id = data.azurerm_client_config.current.object_id
    
    key_permissions = [
      "Get", "List", "Create", "Delete"
    ]
    
    secret_permissions = [
      "Get", "List", "Set", "Delete"
    ]
  }
}
```

### 2. Key Vault Secret
**Resource:** `azurerm_key_vault_secret`

```hcl
resource "azurerm_key_vault_secret" "example" {
  name         = "secret-sauce"
  value        = "szechuan"
  key_vault_id = azurerm_key_vault.example.id
}
```

This reference guide continues with many more services. Would you like me to continue with the complete guide?
