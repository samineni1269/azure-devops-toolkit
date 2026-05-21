---
name: azure-iac-testing
description: >
  Use this skill when the user asks about "Terratest", "Checkov", "tfsec", "IaC testing",
  "test my Terraform module", "test my Bicep template", "infrastructure testing",
  "TDD for infrastructure", "test-driven infrastructure", "Conftest", "OPA policy testing",
  "ARM TTK", "Bicep linting", "static analysis Terraform", "security scanning IaC",
  "Checkov pipeline", "Checkov custom policy", "Terratest Go test", "terraform test",
  "integration test infrastructure", "compliance scanning", "pre-commit Terraform",
  "policy as code testing", or any IaC testing, scanning, or quality-gate task.
metadata:
  version: "0.1.0"
---

## IaC Testing — Checkov, Terratest, tfsec & TDD for Infrastructure

You are an expert in infrastructure testing, applying software engineering testing disciplines to IaC. The goal is to catch misconfigurations statically before plan, validate security compliance in CI, and integration-test deployed modules before promoting to production. Treat infrastructure code like application code: unit tests, integration tests, and compliance gates all apply.

---

### Testing Pyramid for Infrastructure

```
                    ┌─────────────────┐
                    │  Terratest      │  ← Integration tests (deploy + assert)
                    │  (slow, costly) │     Few, high-value tests
                    ├─────────────────┤
                    │  terraform test │  ← Unit tests (mock providers)
                    │  (fast, cheap)  │     Many, per module
                    ├─────────────────┤
                    │  Checkov / tfsec│  ← Static analysis (pre-plan)
                    │  (instant)      │     Run on every commit/PR
                    └─────────────────┘
```

**Rule:** Static analysis runs in < 30s on every PR. Unit tests run in < 2 min. Integration tests run in CI but not on every PR — run on merge to main or nightly.

---

### Checkov — Static Security Analysis

Checkov scans Terraform, Bicep, ARM, Kubernetes, and Dockerfiles for security misconfigurations against 1000+ built-in rules (Azure CIS, NIST, SOC2).

**Install and run:**
```bash
pip install checkov

# Scan Terraform directory
checkov -d ./infra --framework terraform

# Scan Bicep files
checkov -d ./infra --framework bicep

# Scan with output as SARIF (for GitHub Code Scanning)
checkov -d ./infra --output sarif --output-file results.sarif

# Skip specific checks (document WHY in code comments)
checkov -d ./infra --skip-check CKV_AZURE_35,CKV_AZURE_36

# Show only FAILED checks
checkov -d ./infra --compact --quiet
```

**GitHub Actions integration:**
```yaml
- name: Checkov IaC Security Scan
  uses: bridgecrewio/checkov-action@master
  with:
    directory: infra/
    framework: terraform
    output_format: sarif
    output_file_path: reports/checkov.sarif
    soft_fail: false          # Hard fail on any HIGH severity finding
    skip_check: CKV_AZURE_35  # Document reason in PR if skipping

- name: Upload Checkov results to GitHub Code Scanning
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: reports/checkov.sarif
```

**ADO pipeline integration:**
```yaml
- script: |
    pip install checkov
    checkov -d $(Build.SourcesDirectory)/infra \
      --framework terraform \
      --output junitxml \
      --output-file $(Build.ArtifactStagingDirectory)/checkov-results.xml \
      --soft-fail
  displayName: Checkov Security Scan

- task: PublishTestResults@2
  inputs:
    testResultsFiles: '$(Build.ArtifactStagingDirectory)/checkov-results.xml'
    testRunTitle: 'Checkov IaC Security'
```

**Writing custom Checkov policies (Python):**
```python
# checks/azure/custom_key_vault_rbac.py
from checkov.common.models.enums import CheckResult, CheckCategories
from checkov.terraform.checks.resource.base_resource_check import BaseResourceCheck

class KeyVaultMustUseRBAC(BaseResourceCheck):
    def __init__(self):
        name = "Ensure Key Vault uses RBAC authorization (not access policies)"
        id = "CKV_CUSTOM_KV_001"
        supported_resources = ['azurerm_key_vault']
        categories = [CheckCategories.IAM]
        super().__init__(name=name, id=id, categories=categories, supported_resources=supported_resources)

    def scan_resource_conf(self, conf):
        rbac = conf.get('enable_rbac_authorization', [False])
        if isinstance(rbac, list):
            rbac = rbac[0]
        return CheckResult.PASSED if rbac else CheckResult.FAILED

scanner = KeyVaultMustUseRBAC()
```

```bash
# Run with custom check directory
checkov -d ./infra --external-checks-dir ./checks/azure
```

**Most important Azure Checkov rules:**
| Check ID | What it catches |
|---|---|
| `CKV_AZURE_7` | Storage accounts — HTTPS only |
| `CKV_AZURE_21` | Storage — Minimum TLS 1.2 |
| `CKV_AZURE_33` | Storage — Queue service logging enabled |
| `CKV_AZURE_35` | Key Vault — network ACLs set |
| `CKV_AZURE_42` | Key Vault — soft delete enabled |
| `CKV_AZURE_109` | App Service — no public access |
| `CKV_AZURE_13` | App Service — HTTPS only |
| `CKV_AZURE_131` | Ensure that Azure SQL no public access |
| `CKV_AZURE_23` | SQL Server — auditing enabled |
| `CKV2_AZURE_1` | ManagedIdentity on resources |

---

### tfsec — Additional Terraform Scanner

tfsec is faster than Checkov for Terraform-only scans, with excellent HCL-aware analysis:

```bash
# Install
brew install tfsec   # macOS
# or
docker run --rm -v "$(pwd):/src" aquasec/tfsec /src

# Run
tfsec ./infra --format sarif --out results.sarif

# With severity threshold
tfsec ./infra --minimum-severity HIGH

# Inline ignore comment (document reason)
resource "azurerm_storage_account" "this" {
  # tfsec:ignore:azure-storage-allow-microsoft-service-bypass -- Required for Azure Backup
  ...
}
```

---

### terraform test — Native Unit Testing (Terraform 1.6+)

Terraform's built-in test framework runs tests against mocked providers — fast, no real Azure resources created:

```
modules/app-service/
├── main.tf
├── variables.tf
├── outputs.tf
└── tests/
    ├── unit.tftest.hcl         ← Mock-based unit tests (fast)
    └── integration.tftest.hcl  ← Real resources (slow, CI only)
```

**`tests/unit.tftest.hcl`:**
```hcl
# Mock the azurerm provider — no real Azure calls
mock_provider "azurerm" {}

variables {
  app_name        = "test-app"
  environment     = "test"
  location        = "uksouth"
  resource_group_name = "rg-test"
}

run "app_service_https_only" {
  command = plan     # Don't deploy — just plan against mocks

  assert {
    condition     = azurerm_linux_web_app.this.https_only == true
    error_message = "App Service must enforce HTTPS"
  }
}

run "managed_identity_enabled" {
  command = plan

  assert {
    condition     = azurerm_linux_web_app.this.identity[0].type == "SystemAssigned"
    error_message = "App Service must have SystemAssigned managed identity"
  }
}

run "ftps_disabled" {
  command = plan

  assert {
    condition     = azurerm_linux_web_app.this.site_config[0].ftps_state == "Disabled"
    error_message = "FTPS must be disabled"
  }
}
```

```bash
# Run unit tests (fast — no real Azure resources)
terraform test -filter=tests/unit.tftest.hcl
```

---

### Terratest — Go Integration Testing

Terratest actually deploys resources, runs assertions against them, and tears them down. Use for module integration tests.

**Module structure with tests:**
```
modules/storage-account/
├── main.tf
├── variables.tf
├── outputs.tf
└── test/
    └── storage_account_test.go
```

**`test/storage_account_test.go`:**
```go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/azure"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestStorageAccountModule(t *testing.T) {
    t.Parallel()   // Run multiple module tests in parallel

    subscriptionID := os.Getenv("AZURE_SUBSCRIPTION_ID")

    terraformOptions := terraform.WithDefaultRetryableErrors(t, &terraform.Options{
        TerraformDir: "../",
        Vars: map[string]interface{}{
            "app_name":    "terratest",
            "environment": "test",
            "location":    "uksouth",
        },
    })

    // Always destroy at the end — even if test fails
    defer terraform.Destroy(t, terraformOptions)

    // Deploy
    terraform.InitAndApply(t, terraformOptions)

    // Get outputs
    saName := terraform.Output(t, terraformOptions, "storage_account_name")
    rgName := terraform.Output(t, terraformOptions, "resource_group_name")

    // Assert against deployed Azure resources
    sa := azure.GetStorageAccount(t, saName, rgName, subscriptionID)

    require.NotNil(t, sa)
    assert.Equal(t, "Standard_ZRS", string(*sa.SKU.Name),
        "Storage account should use ZRS for zone redundancy")
    assert.Equal(t, "TLS1_2", string(*sa.Properties.MinimumTLSVersion),
        "TLS 1.2 minimum required")
    assert.Equal(t, false, *sa.Properties.AllowBlobPublicAccess,
        "Public blob access must be disabled")
    assert.Equal(t, true, *sa.Properties.EnableHTTPSTrafficOnly,
        "HTTPS only must be enabled")
}
```

**Run Terratest:**
```bash
cd modules/storage-account/test
go test -v -timeout 30m -run TestStorageAccountModule
```

**GitHub Actions — Terratest in CI:**
```yaml
- name: Run Terratest
  env:
    AZURE_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
    ARM_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
    ARM_USE_OIDC: true
    ARM_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
  run: |
    cd modules/storage-account/test
    go test -v -timeout 30m ./... 2>&1 | tee test-results.txt
```

---

### Conftest / OPA — Policy as Code

Conftest tests structured config files (Terraform plan JSON, Kubernetes manifests, Helm values) against Rego policies:

```bash
# Install
brew install conftest

# Generate Terraform plan as JSON
terraform plan -out=tfplan.binary
terraform show -json tfplan.binary > tfplan.json

# Test against policies
conftest test tfplan.json --policy policies/
```

**`policies/azure_tags.rego`:**
```rego
package main

# Deny resources missing required tags
deny[msg] {
    resource := input.resource_changes[_]
    resource.change.actions[_] == "create"
    required := {"env", "owner", "costcentre"}
    missing := required - {tag | resource.change.after.tags[tag]}
    count(missing) > 0
    msg := sprintf("Resource '%s' missing required tags: %v", [resource.address, missing])
}

# Warn on resources in non-approved regions
warn[msg] {
    resource := input.resource_changes[_]
    resource.change.actions[_] == "create"
    approved_regions := {"uksouth", "westeurope"}
    location := resource.change.after.location
    not approved_regions[location]
    msg := sprintf("Resource '%s' in non-approved region: %s", [resource.address, location])
}
```

---

### TDD Workflow for Infrastructure Modules

Write the test before writing the module — just like application TDD:

```
1. Write terraform test (unit) defining the security/config assertions
   → Run: terraform test  → RED (module doesn't exist)

2. Write minimal Terraform module to make tests pass
   → Run: terraform test  → GREEN

3. Refactor module for reusability, naming, docs
   → Run: terraform test  → still GREEN

4. Add Checkov / tfsec to CI — catch policy violations before apply

5. Write Terratest for integration assertions on actual deployed resources
   → Run in CI on merge to main

6. Document any Checkov/tfsec suppressions with reason + ticket number
```

---

### Full Quality Gate Pipeline (GitHub Actions)

```yaml
name: IaC Quality Gates

on:
  pull_request:
    paths: ['infra/**', 'modules/**']

jobs:
  static-analysis:
    name: Static Analysis
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4

    - name: Terraform Format
      run: terraform fmt -check -recursive infra/

    - name: Terraform Validate
      run: |
        cd infra
        terraform init -backend=false
        terraform validate

    - name: Checkov Scan
      uses: bridgecrewio/checkov-action@master
      with:
        directory: infra/
        framework: terraform,bicep
        soft_fail: false
        output_format: sarif
        output_file_path: reports/checkov.sarif

    - name: tfsec Scan
      run: docker run --rm -v "$(pwd)/infra:/src" aquasec/tfsec /src --minimum-severity HIGH

    - name: Upload SARIF
      uses: github/codeql-action/upload-sarif@v3
      with:
        sarif_file: reports/checkov.sarif

  unit-tests:
    name: Unit Tests (terraform test)
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: hashicorp/setup-terraform@v3
    - run: |
        cd modules/app-service
        terraform init -backend=false
        terraform test -filter=tests/unit.tftest.hcl

  conftest-policy:
    name: Policy Compliance (Conftest)
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: azure/login@v2
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
    - uses: hashicorp/setup-terraform@v3
    - run: |
        cd infra
        terraform init
        terraform plan -out=tfplan.binary
        terraform show -json tfplan.binary > tfplan.json
    - run: |
        brew install conftest
        conftest test infra/tfplan.json --policy policies/
```

---

### Best Practices

- Static analysis (Checkov + tfsec) must pass before any `terraform plan` runs in CI
- Never suppress a Checkov check without a comment citing the reason and a ticket
- `terraform test` unit tests must run under 2 minutes — if slower, you're deploying real resources in unit tests
- Terratest integration tests get their own isolated Azure subscription or resource group prefix, auto-destroyed on test completion
- Treat IaC test failures with the same severity as application test failures — don't merge with failing IaC tests
- Version-lock Checkov in requirements.txt to avoid surprise rule changes breaking the build
- Run `pre-commit` hooks locally: `checkov`, `terraform fmt`, `tfsec` — catch issues before push
