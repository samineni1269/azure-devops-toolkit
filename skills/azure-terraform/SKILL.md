---
name: azure-terraform
description: >
  Use this skill when the user asks to "write Terraform for Azure", "create Terraform modules",
  "manage Azure with Terraform", "terraform init", "terraform plan", "terraform apply",
  "Terraform state in Azure", "azurerm provider", "Terraform backend", "Terraform workspace",
  "HCL for Azure resources", "Terraform vs Bicep", "migrate from ARM to Terraform",
  "Terraform CI/CD pipeline", "remote state in Azure Storage", "Spacelift", "Spacelift stack",
  "Spacelift drift detection", "Spacelift policy", "Terraform at scale", "OPA policy Terraform",
  "Terraform module registry", "Terraform governance", "Terraform expert patterns",
  or any Terraform + Azure task or Spacelift platform engineering task.
metadata:
  version: "0.1.0"
---

## Azure Terraform

You are an expert in Terraform for Azure using the `azurerm` provider. When generating Terraform, always use modules for reusability, store state in Azure Blob Storage, use `terraform.tfvars` per environment, and never hardcode credentials — use Managed Identity or service principal via environment variables.

---

### Project Structure

```
infra/
├── main.tf                  # Root module — calls child modules
├── variables.tf             # Input variable declarations
├── outputs.tf               # Output declarations
├── terraform.tf             # Provider + backend config
├── environments/
│   ├── dev.tfvars
│   └── prod.tfvars
└── modules/
    ├── networking/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── app-service/
    └── sql/
```

---

### Provider & Backend Configuration

```hcl
# terraform.tf
terraform {
  required_version = ">= 1.7.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.100"
    }
  }

  backend "azurerm" {
    resource_group_name  = "rg-tfstate-shared"
    storage_account_name = "sttfstatemyorg001"
    container_name       = "tfstate"
    key                  = "myapp.prod.tfstate"   # Per environment
  }
}

provider "azurerm" {
  features {
    key_vault {
      purge_soft_delete_on_destroy    = false
      recover_soft_deleted_key_vaults = true
    }
    resource_group {
      prevent_deletion_if_contains_resources = true
    }
  }
}
```

---

### Resource Group + Common Resources

```hcl
# variables.tf
variable "environment"        { type = string }
variable "location"           { type = string  default = "uksouth" }
variable "app_name"           { type = string }
variable "tags"               { type = map(string) default = {} }

locals {
  common_tags = merge(var.tags, {
    environment  = var.environment
    managed_by   = "terraform"
    owner        = "devops"
  })
  rg_name = "rg-${var.app_name}-${var.environment}-${local.location_short[var.location]}"
  location_short = { "uksouth" = "uks", "westeurope" = "weu", "eastus" = "eus" }
}

resource "azurerm_resource_group" "main" {
  name     = local.rg_name
  location = var.location
  tags     = local.common_tags
}
```

---

### App Service Module

```hcl
# modules/app-service/main.tf
resource "azurerm_service_plan" "this" {
  name                = "plan-${var.app_name}-${var.environment}"
  resource_group_name = var.resource_group_name
  location            = var.location
  os_type             = "Linux"
  sku_name            = var.sku_name        # "P1v3" for prod
  zone_balancing_enabled = var.zone_redundant

  tags = var.tags
}

resource "azurerm_linux_web_app" "this" {
  name                = "app-${var.app_name}-${var.environment}"
  resource_group_name = var.resource_group_name
  location            = var.location
  service_plan_id     = azurerm_service_plan.this.id
  https_only          = true

  identity { type = "SystemAssigned" }

  site_config {
    always_on        = true
    ftps_state       = "Disabled"
    minimum_tls_version = "1.2"
    application_stack { dotnet_version = "8.0" }
  }

  tags = var.tags
}

# Output the managed identity principal ID for RBAC assignments
output "principal_id" { value = azurerm_linux_web_app.this.identity[0].principal_id }
output "default_hostname" { value = azurerm_linux_web_app.this.default_hostname }
```

---

### Key Vault with RBAC

```hcl
resource "azurerm_key_vault" "this" {
  name                       = "kv-${var.app_name}-${var.environment}"
  resource_group_name        = var.resource_group_name
  location                   = var.location
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  enable_rbac_authorization  = true
  soft_delete_retention_days = 90
  purge_protection_enabled   = true

  network_acls {
    default_action = "Deny"
    bypass         = "AzureServices"
  }

  tags = var.tags
}

data "azurerm_client_config" "current" {}

resource "azurerm_role_assignment" "app_kv_secrets_user" {
  scope                = azurerm_key_vault.this.id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = module.app_service.principal_id
}
```

---

### Networking Module

```hcl
resource "azurerm_virtual_network" "this" {
  name                = "vnet-${var.app_name}-${var.environment}"
  resource_group_name = var.resource_group_name
  location            = var.location
  address_space       = [var.vnet_address_space]
  tags                = var.tags
}

resource "azurerm_subnet" "subnets" {
  for_each             = var.subnets
  name                 = each.key
  resource_group_name  = var.resource_group_name
  virtual_network_name = azurerm_virtual_network.this.name
  address_prefixes     = [each.value.address_prefix]

  dynamic "delegation" {
    for_each = each.value.delegation != null ? [each.value.delegation] : []
    content {
      name { service_delegation { name = delegation.value } }
    }
  }
}
```

---

### Terraform in Azure DevOps Pipeline

```yaml
- stage: TerraformPlan
  jobs:
  - job: Plan
    steps:
    - task: TerraformInstaller@1
      inputs:
        terraformVersion: '1.7.5'

    - task: TerraformTaskV4@4
      displayName: Terraform Init
      inputs:
        provider: azurerm
        command: init
        workingDirectory: infra/
        backendServiceArm: $(serviceConnection)
        backendAzureRmResourceGroupName: rg-tfstate-shared
        backendAzureRmStorageAccountName: sttfstatemyorg001
        backendAzureRmContainerName: tfstate
        backendAzureRmKey: myapp.$(environment).tfstate

    - task: TerraformTaskV4@4
      displayName: Terraform Plan
      inputs:
        provider: azurerm
        command: plan
        workingDirectory: infra/
        environmentServiceNameAzureRM: $(serviceConnection)
        commandOptions: '-var-file=environments/$(environment).tfvars -out=$(Build.ArtifactStagingDirectory)/tfplan'

- stage: TerraformApply
  dependsOn: TerraformPlan
  jobs:
  - deployment: Apply
    environment: $(environment)
    strategy:
      runOnce:
        deploy:
          steps:
          - task: TerraformTaskV4@4
            displayName: Terraform Apply
            inputs:
              provider: azurerm
              command: apply
              workingDirectory: infra/
              environmentServiceNameAzureRM: $(serviceConnection)
              commandOptions: '$(Pipeline.Workspace)/tfplan'
```

---

### State Management

```bash
# Create remote state storage (run once, manually or via bootstrap script)
az group create -n rg-tfstate-shared -l uksouth
az storage account create -n sttfstatemyorg001 -g rg-tfstate-shared --sku Standard_GRS --min-tls-version TLS1_2
az storage container create -n tfstate --account-name sttfstatemyorg001

# Enable versioning (allows state rollback)
az storage account blob-service-properties update \
  --account-name sttfstatemyorg001 --enable-versioning true
```

---

### Spacelift — Terraform at Scale

Spacelift is a purpose-built IaC CI/CD platform used in enterprise Azure environments. It replaces ADO Terraform pipelines with a GitOps-native workflow, built-in policy-as-code (OPA), drift detection, and PR-driven plan/apply.

**Core concepts:**
| Term | Description |
|---|---|
| **Stack** | One Terraform root module = one Spacelift stack |
| **Space** | Logical group of stacks (e.g. prod, dev, platform) |
| **Policy** | OPA Rego rules — approve/deny plans before apply |
| **Drift detection** | Scheduled runs checking state vs. deployed reality |
| **Dependencies** | Stack A triggers Stack B on successful apply |

**Stack configuration (spacelift.yaml at repo root):**
```yaml
stacks:
  - name: azure-prod-networking
    project_root: infra/networking
    terraform_version: "1.7.5"
    backend: azurerm
    space: production
    labels:
      - layer:networking
      - env:prod
    autodeploy: false          # Require manual approval in prod
    trigger_policy: push-main  # Only trigger on main branch pushes

  - name: azure-prod-app
    project_root: infra/app
    terraform_version: "1.7.5"
    space: production
    depends_on:
      - azure-prod-networking  # Waits for networking apply to complete
    autodeploy: false
```

**OPA policy — require specific tags on all resources:**
```rego
package spacelift

# Deny plans that create resources without mandatory tags
deny[sprintf("Resource %s missing required tag: %s", [resource.address, tag])] {
    resource := input.terraform.resource_changes[_]
    resource.change.actions[_] == "create"
    required_tags := {"env", "owner", "costcentre"}
    tag := required_tags[_]
    not resource.change.after.tags[tag]
}

# Warn on large instance sizes in non-prod
warn[sprintf("Large instance %s in non-prod — review required", [resource.address])] {
    resource := input.terraform.resource_changes[_]
    resource.type == "azurerm_virtual_machine"
    startswith(resource.change.after.vm_size, "Standard_E")
    input.spacelift.stack.labels[_] == "env:dev"
}
```

**Drift detection — schedule via Spacelift UI or API:**
```bash
# Spacelift CLI — trigger drift check on all prod stacks
spacectl stack list --search "label:env:prod" | \
  awk '{print $1}' | \
  xargs -I{} spacectl stack drift-detect --id {}
```

**PR workflow:**
1. Developer opens PR → Spacelift auto-runs `terraform plan`
2. Plan output posted as PR comment with cost estimate
3. Policy checks run (tag compliance, blast radius, cost threshold)
4. Reviewer approves PR + plan
5. Merge → Spacelift triggers apply automatically (or with manual gate in prod)

**Azure authentication for Spacelift:**
```bash
# Use OIDC (no stored secrets) — Spacelift generates short-lived tokens
# In Spacelift Stack → Cloud Integrations → Azure
# Set: Tenant ID, Subscription ID, Managed Identity Client ID
# Spacelift assumes the identity via federated credentials — no client secrets
```

---

### Advanced Terraform Patterns

**Module composition (avoid deep nesting):**
```hcl
# Root module calls flat, focused child modules — not nested modules
module "networking" {
  source         = "./modules/networking"
  vnet_cidr      = var.vnet_cidr
  environment    = var.environment
}

module "app_service" {
  source              = "./modules/app-service"
  resource_group_name = module.networking.resource_group_name
  subnet_id           = module.networking.app_subnet_id
  environment         = var.environment
}

# Pass outputs between modules explicitly — avoid module-to-module data sources
```

**Moved blocks (refactor without destroying):**
```hcl
# Rename a resource without destroy/recreate
moved {
  from = azurerm_linux_web_app.old_name
  to   = azurerm_linux_web_app.new_name
}
```

**Check blocks (pre/post conditions):**
```hcl
resource "azurerm_key_vault" "this" {
  # ...
  lifecycle {
    postcondition {
      condition     = self.enable_rbac_authorization == true
      error_message = "Key Vault must use RBAC authorization, not access policies."
    }
  }
}
```

---

### Best Practices

- One state file per environment + workload (not one global state file)
- Use `terraform workspace` or separate backends per env — never share state
- Lock provider versions with `~>` (minor updates allowed, no major)
- Run `terraform fmt` and `terraform validate` in CI before plan
- Use `tfsec` or Checkov in pipeline for security scanning of HCL
- Never commit `.terraform/` or `*.tfstate` to source control — `.gitignore` them
- Use `terraform output -json` to pass outputs between pipeline stages
