# Scenario-Based Practice - Real-World Azure Terraform Problems

## 🎯 Scenario 1: Multi-Tier Web Application Deployment

### Business Requirement
Deploy a production-ready web application with:
- Frontend (Web App)
- Backend API (App Service)
- Database (Azure SQL)
- Caching Layer (Redis)
- Load Balancer
- Separate dev, staging, and production environments

### Solution

```hcl
# variables.tf
variable "environment" {
  description = "Environment name"
  type        = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "East US"
}

variable "project_name" {
  description = "Project name"
  type        = string
}

# locals.tf
locals {
  common_tags = {
    Environment = var.environment
    Project     = var.project_name
    ManagedBy   = "Terraform"
    CreatedAt   = timestamp()
  }
  
  name_prefix = "${var.project_name}-${var.environment}"
  
  sku_map = {
    dev     = { app = "B1", db = "Basic", redis = "Basic" }
    staging = { app = "S1", db = "S0", redis = "Standard" }
    prod    = { app = "P1v2", db = "S3", redis = "Premium" }
  }
}

# main.tf
resource "azurerm_resource_group" "main" {
  name     = "${local.name_prefix}-rg"
  location = var.location
  tags     = local.common_tags
}

# Virtual Network
resource "azurerm_virtual_network" "main" {
  name                = "${local.name_prefix}-vnet"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  address_space       = ["10.0.0.0/16"]
  tags                = local.common_tags
}

# Subnets
resource "azurerm_subnet" "frontend" {
  name                 = "frontend-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.1.0/24"]
  
  delegation {
    name = "delegation"
    service_delegation {
      name = "Microsoft.Web/serverFarms"
      actions = [
        "Microsoft.Network/virtualNetworks/subnets/action"
      ]
    }
  }
}

resource "azurerm_subnet" "backend" {
  name                 = "backend-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.2.0/24"]
  
  delegation {
    name = "delegation"
    service_delegation {
      name = "Microsoft.Web/serverFarms"
    }
  }
}

resource "azurerm_subnet" "database" {
  name                 = "database-subnet"
  resource_group_name  = azurerm_resource_group.main.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.0.3.0/24"]
  service_endpoints    = ["Microsoft.Sql"]
}

# App Service Plans
resource "azurerm_service_plan" "frontend" {
  name                = "${local.name_prefix}-frontend-plan"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  os_type             = "Linux"
  sku_name            = local.sku_map[var.environment].app
  tags                = local.common_tags
}

resource "azurerm_service_plan" "backend" {
  name                = "${local.name_prefix}-backend-plan"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  os_type             = "Linux"
  sku_name            = local.sku_map[var.environment].app
  tags                = local.common_tags
}

# Frontend Web App
resource "azurerm_linux_web_app" "frontend" {
  name                      = "${local.name_prefix}-frontend"
  resource_group_name       = azurerm_resource_group.main.name
  location                  = azurerm_service_plan.frontend.location
  service_plan_id           = azurerm_service_plan.frontend.id
  virtual_network_subnet_id = azurerm_subnet.frontend.id
  
  site_config {
    always_on = var.environment == "prod" ? true : false
    
    application_stack {
      node_version = "18-lts"
    }
    
    health_check_path = "/health"
  }
  
  app_settings = {
    "API_URL"                      = "https://${azurerm_linux_web_app.backend.default_hostname}"
    "APPLICATIONINSIGHTS_CONNECTION_STRING" = azurerm_application_insights.main.connection_string
    "REDIS_CONNECTION_STRING"      = azurerm_redis_cache.main.primary_connection_string
  }
  
  connection_string {
    name  = "Database"
    type  = "SQLAzure"
    value = "Server=${azurerm_mssql_server.main.fully_qualified_domain_name};Database=${azurerm_mssql_database.main.name};User Id=${azurerm_mssql_server.main.administrator_login};Password=${random_password.sql_admin.result};"
  }
  
  tags = local.common_tags
}

# Backend API
resource "azurerm_linux_web_app" "backend" {
  name                      = "${local.name_prefix}-backend"
  resource_group_name       = azurerm_resource_group.main.name
  location                  = azurerm_service_plan.backend.location
  service_plan_id           = azurerm_service_plan.backend.id
  virtual_network_subnet_id = azurerm_subnet.backend.id
  
  site_config {
    always_on = var.environment == "prod" ? true : false
    
    application_stack {
      node_version = "18-lts"
    }
    
    health_check_path = "/api/health"
    
    cors {
      allowed_origins = ["https://${azurerm_linux_web_app.frontend.default_hostname}"]
    }
  }
  
  app_settings = {
    "DATABASE_CONNECTION_STRING"   = "Server=${azurerm_mssql_server.main.fully_qualified_domain_name};Database=${azurerm_mssql_database.main.name};User Id=${azurerm_mssql_server.main.administrator_login};Password=${random_password.sql_admin.result};"
    "REDIS_CONNECTION_STRING"      = azurerm_redis_cache.main.primary_connection_string
    "APPLICATIONINSIGHTS_CONNECTION_STRING" = azurerm_application_insights.main.connection_string
  }
  
  tags = local.common_tags
}

# SQL Server
resource "random_password" "sql_admin" {
  length  = 24
  special = true
}

resource "azurerm_mssql_server" "main" {
  name                         = "${local.name_prefix}-sqlserver"
  resource_group_name          = azurerm_resource_group.main.name
  location                     = azurerm_resource_group.main.location
  version                      = "12.0"
  administrator_login          = "sqladmin"
  administrator_login_password = random_password.sql_admin.result
  minimum_tls_version          = "1.2"
  
  azuread_administrator {
    login_username = "AzureAD Admin"
    object_id      = data.azurerm_client_config.current.object_id
  }
  
  tags = local.common_tags
}

# SQL Database
resource "azurerm_mssql_database" "main" {
  name      = "${local.name_prefix}-db"
  server_id = azurerm_mssql_server.main.id
  sku_name  = local.sku_map[var.environment].db
  
  max_size_gb = var.environment == "prod" ? 250 : 10
  
  short_term_retention_policy {
    retention_days = 7
  }
  
  long_term_retention_policy {
    weekly_retention  = var.environment == "prod" ? "P4W" : null
    monthly_retention = var.environment == "prod" ? "P12M" : null
  }
  
  tags = local.common_tags
}

# SQL Firewall Rule - Allow Azure Services
resource "azurerm_mssql_firewall_rule" "azure_services" {
  name             = "AllowAzureServices"
  server_id        = azurerm_mssql_server.main.id
  start_ip_address = "0.0.0.0"
  end_ip_address   = "0.0.0.0"
}

# SQL Virtual Network Rule
resource "azurerm_mssql_virtual_network_rule" "database" {
  name      = "database-vnet-rule"
  server_id = azurerm_mssql_server.main.id
  subnet_id = azurerm_subnet.database.id
}

# Redis Cache
resource "azurerm_redis_cache" "main" {
  name                = "${local.name_prefix}-redis"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  capacity            = var.environment == "prod" ? 2 : 0
  family              = var.environment == "prod" ? "P" : "C"
  sku_name            = local.sku_map[var.environment].redis
  enable_non_ssl_port = false
  minimum_tls_version = "1.2"
  
  redis_configuration {
    maxmemory_policy = "allkeys-lru"
  }
  
  tags = local.common_tags
}

# Application Insights
resource "azurerm_log_analytics_workspace" "main" {
  name                = "${local.name_prefix}-workspace"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  sku                 = "PerGB2018"
  retention_in_days   = var.environment == "prod" ? 90 : 30
  tags                = local.common_tags
}

resource "azurerm_application_insights" "main" {
  name                = "${local.name_prefix}-appinsights"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  workspace_id        = azurerm_log_analytics_workspace.main.id
  application_type    = "web"
  tags                = local.common_tags
}

# Key Vault for Secrets
data "azurerm_client_config" "current" {}

resource "azurerm_key_vault" "main" {
  name                       = "${local.name_prefix}-kv"
  location                   = azurerm_resource_group.main.location
  resource_group_name        = azurerm_resource_group.main.name
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  soft_delete_retention_days = 7
  purge_protection_enabled   = var.environment == "prod" ? true : false
  
  access_policy {
    tenant_id = data.azurerm_client_config.current.tenant_id
    object_id = data.azurerm_client_config.current.object_id
    
    secret_permissions = [
      "Get", "List", "Set", "Delete", "Recover", "Backup", "Restore"
    ]
  }
  
  # App Service Managed Identity Access
  access_policy {
    tenant_id = data.azurerm_client_config.current.tenant_id
    object_id = azurerm_linux_web_app.backend.identity[0].principal_id
    
    secret_permissions = [
      "Get", "List"
    ]
  }
  
  tags = local.common_tags
}

# Store SQL password in Key Vault
resource "azurerm_key_vault_secret" "sql_password" {
  name         = "sql-admin-password"
  value        = random_password.sql_admin.result
  key_vault_id = azurerm_key_vault.main.id
}

# outputs.tf
output "frontend_url" {
  description = "Frontend Web App URL"
  value       = "https://${azurerm_linux_web_app.frontend.default_hostname}"
}

output "backend_url" {
  description = "Backend API URL"
  value       = "https://${azurerm_linux_web_app.backend.default_hostname}"
}

output "sql_server_fqdn" {
  description = "SQL Server FQDN"
  value       = azurerm_mssql_server.main.fully_qualified_domain_name
}

output "redis_hostname" {
  description = "Redis Cache hostname"
  value       = azurerm_redis_cache.main.hostname
}

output "application_insights_key" {
  description = "Application Insights Instrumentation Key"
  value       = azurerm_application_insights.main.instrumentation_key
  sensitive   = true
}
```

### Deployment

```bash
# Development
terraform workspace new dev
terraform apply -var="environment=dev" -var="project_name=myapp"

# Staging
terraform workspace new staging
terraform apply -var="environment=staging" -var="project_name=myapp"

# Production
terraform workspace new prod
terraform apply -var="environment=prod" -var="project_name=myapp"
```

---

## 🎯 Scenario 2: Disaster Recovery Setup

### Business Requirement
Implement disaster recovery with:
- Primary region: East US
- Secondary region: West US
- Geo-redundant database
- Traffic Manager for failover
- Automated backups
- Quick recovery capability

### Solution

```hcl
# variables.tf
variable "primary_region" {
  description = "Primary Azure region"
  type        = string
  default     = "East US"
}

variable "secondary_region" {
  description = "Secondary Azure region for DR"
  type        = string
  default     = "West US"
}

variable "project_name" {
  type = string
}

# main.tf
# Primary Region Resources
module "primary" {
  source = "./modules/regional-deployment"
  
  location            = var.primary_region
  project_name        = var.project_name
  environment         = "prod"
  is_primary          = true
  failover_priority   = 0
}

# Secondary Region Resources (DR)
module "secondary" {
  source = "./modules/regional-deployment"
  
  location            = var.secondary_region
  project_name        = var.project_name
  environment         = "prod"
  is_primary          = false
  failover_priority   = 1
}

# Traffic Manager Profile
resource "azurerm_traffic_manager_profile" "main" {
  name                   = "${var.project_name}-tm"
  resource_group_name    = module.primary.resource_group_name
  traffic_routing_method = "Priority"
  
  dns_config {
    relative_name = var.project_name
    ttl           = 30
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

# Primary Endpoint
resource "azurerm_traffic_manager_azure_endpoint" "primary" {
  name               = "primary-endpoint"
  profile_id         = azurerm_traffic_manager_profile.main.id
  target_resource_id = module.primary.web_app_id
  priority           = 1
  weight             = 100
}

# Secondary Endpoint (Failover)
resource "azurerm_traffic_manager_azure_endpoint" "secondary" {
  name               = "secondary-endpoint"
  profile_id         = azurerm_traffic_manager_profile.main.id
  target_resource_id = module.secondary.web_app_id
  priority           = 2
  weight             = 100
}

# Cosmos DB with Multi-Region
resource "azurerm_cosmosdb_account" "main" {
  name                = "${var.project_name}-cosmos"
  location            = var.primary_region
  resource_group_name = module.primary.resource_group_name
  offer_type          = "Standard"
  kind                = "GlobalDocumentDB"
  
  consistency_policy {
    consistency_level       = "Session"
    max_interval_in_seconds = 10
    max_staleness_prefix    = 200
  }
  
  # Primary Region
  geo_location {
    location          = var.primary_region
    failover_priority = 0
  }
  
  # Secondary Region (DR)
  geo_location {
    location          = var.secondary_region
    failover_priority = 1
  }
  
  enable_automatic_failover = true
  enable_multiple_write_locations = false
  
  backup {
    type                = "Periodic"
    interval_in_minutes = 240
    retention_in_hours  = 720
    storage_redundancy  = "Geo"
  }
}

# Azure Site Recovery
resource "azurerm_recovery_services_vault" "main" {
  name                = "${var.project_name}-vault"
  location            = var.primary_region
  resource_group_name = module.primary.resource_group_name
  sku                 = "Standard"
  
  soft_delete_enabled = true
}

# Backup Policy
resource "azurerm_backup_policy_vm" "main" {
  name                = "vm-backup-policy"
  resource_group_name = module.primary.resource_group_name
  recovery_vault_name = azurerm_recovery_services_vault.main.name
  
  timezone = "UTC"
  
  backup {
    frequency = "Daily"
    time      = "23:00"
  }
  
  retention_daily {
    count = 30
  }
  
  retention_weekly {
    count    = 12
    weekdays = ["Sunday"]
  }
  
  retention_monthly {
    count    = 12
    weekdays = ["Sunday"]
    weeks    = ["First"]
  }
  
  retention_yearly {
    count    = 5
    weekdays = ["Sunday"]
    weeks    = ["First"]
    months   = ["January"]
  }
}

# modules/regional-deployment/main.tf
variable "location" { type = string }
variable "project_name" { type = string }
variable "environment" { type = string }
variable "is_primary" { type = bool }
variable "failover_priority" { type = number }

resource "azurerm_resource_group" "main" {
  name     = "${var.project_name}-${var.location}-rg"
  location = var.location
}

resource "azurerm_service_plan" "main" {
  name                = "${var.project_name}-${var.location}-plan"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  os_type             = "Linux"
  sku_name            = "P1v2"
}

resource "azurerm_linux_web_app" "main" {
  name                = "${var.project_name}-${var.location}-app"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_service_plan.main.location
  service_plan_id     = azurerm_service_plan.main.id
  
  site_config {
    always_on = true
    health_check_path = "/health"
    
    application_stack {
      node_version = "18-lts"
    }
  }
  
  app_settings = {
    "REGION"     = var.location
    "IS_PRIMARY" = tostring(var.is_primary)
  }
}

output "resource_group_name" {
  value = azurerm_resource_group.main.name
}

output "web_app_id" {
  value = azurerm_linux_web_app.main.id
}
```

---

## 🎯 Scenario 3: Auto-Scaling Microservices on AKS

### Business Requirement
Deploy microservices architecture with:
- AKS cluster with auto-scaling
- Multiple microservices
- Azure Container Registry
- Application Gateway Ingress
- Monitoring and logging
- CI/CD ready

### Solution

```hcl
# main.tf
resource "azurerm_resource_group" "main" {
  name     = "${var.project_name}-aks-rg"
  location = var.location
}

# Container Registry
resource "azurerm_container_registry" "main" {
  name                = "${var.project_name}acr"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  sku                 = "Premium"
  admin_enabled       = false
  
  georeplications {
    location = var.secondary_location
    tags     = {}
  }
}

# AKS Cluster
resource "azurerm_kubernetes_cluster" "main" {
  name                = "${var.project_name}-aks"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  dns_prefix          = "${var.project_name}-aks"
  kubernetes_version  = "1.27"
  
  default_node_pool {
    name                = "system"
    node_count          = 2
    vm_size             = "Standard_D2s_v3"
    type                = "VirtualMachineScaleSets"
    enable_auto_scaling = true
    min_count           = 2
    max_count           = 5
    os_disk_size_gb     = 30
    
    upgrade_settings {
      max_surge = "10%"
    }
  }
  
  identity {
    type = "SystemAssigned"
  }
  
  network_profile {
    network_plugin    = "azure"
    load_balancer_sku = "standard"
    network_policy    = "calico"
  }
  
  azure_policy_enabled = true
  
  oms_agent {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id
  }
  
  key_vault_secrets_provider {
    secret_rotation_enabled = true
  }
}

# Additional Node Pool for Workloads
resource "azurerm_kubernetes_cluster_node_pool" "workload" {
  name                  = "workload"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.main.id
  vm_size               = "Standard_D4s_v3"
  node_count            = 3
  enable_auto_scaling   = true
  min_count             = 2
  max_count             = 10
  
  node_labels = {
    "workload" = "microservices"
  }
  
  node_taints = [
    "workload=microservices:NoSchedule"
  ]
}

# ACR Role Assignment
resource "azurerm_role_assignment" "aks_acr" {
  principal_id                     = azurerm_kubernetes_cluster.main.kubelet_identity[0].object_id
  role_definition_name             = "AcrPull"
  scope                            = azurerm_container_registry.main.id
  skip_service_principal_aad_check = true
}

# Log Analytics
resource "azurerm_log_analytics_workspace" "main" {
  name                = "${var.project_name}-workspace"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  sku                 = "PerGB2018"
  retention_in_days   = 90
}

# Application Gateway
resource "azurerm_public_ip" "agw" {
  name                = "${var.project_name}-agw-pip"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  allocation_method   = "Static"
  sku                 = "Standard"
}

resource "azurerm_application_gateway" "main" {
  name                = "${var.project_name}-agw"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  
  sku {
    name     = "WAF_v2"
    tier     = "WAF_v2"
    capacity = 2
  }
  
  waf_configuration {
    enabled          = true
    firewall_mode    = "Prevention"
    rule_set_type    = "OWASP"
    rule_set_version = "3.2"
  }
  
  gateway_ip_configuration {
    name      = "gateway-ip-config"
    subnet_id = azurerm_subnet.agw.id
  }
  
  frontend_port {
    name = "frontend-port"
    port = 80
  }
  
  frontend_ip_configuration {
    name                 = "frontend-ip"
    public_ip_address_id = azurerm_public_ip.agw.id
  }
  
  backend_address_pool {
    name = "aks-backend"
  }
  
  backend_http_settings {
    name                  = "http-settings"
    cookie_based_affinity = "Disabled"
    port                  = 80
    protocol              = "Http"
    request_timeout       = 60
    probe_name            = "health-probe"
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
    backend_address_pool_name  = "aks-backend"
    backend_http_settings_name = "http-settings"
    priority                   = 1
  }
  
  probe {
    name                = "health-probe"
    protocol            = "Http"
    path                = "/health"
    interval            = 30
    timeout             = 30
    unhealthy_threshold = 3
    host                = "127.0.0.1"
  }
}

# Helm Release for NGINX Ingress (Alternative to AppGW)
resource "helm_release" "nginx_ingress" {
  name       = "nginx-ingress"
  repository = "https://kubernetes.github.io/ingress-nginx"
  chart      = "ingress-nginx"
  namespace  = "ingress-nginx"
  create_namespace = true
  
  set {
    name  = "controller.service.type"
    value = "LoadBalancer"
  }
  
  set {
    name  = "controller.metrics.enabled"
    value = "true"
  }
}

# outputs.tf
output "aks_cluster_name" {
  value = azurerm_kubernetes_cluster.main.name
}

output "aks_cluster_id" {
  value = azurerm_kubernetes_cluster.main.id
}

output "acr_login_server" {
  value = azurerm_container_registry.main.login_server
}

output "kube_config" {
  value     = azurerm_kubernetes_cluster.main.kube_config_raw
  sensitive = true
}
```

### Kubernetes Manifests (for deployment)

```yaml
# microservice-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-service
  template:
    metadata:
      labels:
        app: api-service
    spec:
      containers:
      - name: api
        image: ${ACR_LOGIN_SERVER}/api-service:latest
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  selector:
    app: api-service
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

## 📝 Practice Tasks

### Task 1: Deploy the Multi-Tier Application
1. Set up your Azure credentials
2. Deploy to dev environment
3. Verify all resources are created
4. Test the application
5. Deploy to staging and prod

### Task 2: Implement Disaster Recovery
1. Deploy primary and secondary regions
2. Configure Traffic Manager
3. Test failover scenarios
4. Document recovery procedures

### Task 3: Deploy Microservices on AKS
1. Create AKS cluster
2. Deploy multiple microservices
3. Configure auto-scaling
4. Set up monitoring
5. Test load balancing

### Task 4: Cost Optimization Challenge
- Review deployed resources
- Identify cost-saving opportunities
- Implement cost controls
- Set up budgets and alerts

---

## 🎯 Success Criteria

✅ All resources deploy successfully  
✅ No manual configuration needed  
✅ Environments are identical  
✅ Failover works automatically  
✅ Auto-scaling responds to load  
✅ Monitoring captures all metrics  
✅ Costs are within budget  
✅ Security best practices followed  

