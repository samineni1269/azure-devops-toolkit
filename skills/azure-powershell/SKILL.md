---
name: azure-powershell
description: >
  Use this skill when the user asks to "write a PowerShell script for Azure", "automate Azure with PowerShell",
  "use the Az module", "write a script to deploy resources", "PowerShell to manage VMs",
  "automate Azure AD with PowerShell", "write a runbook", "Az PowerShell cmdlets",
  "script Azure resource management", or needs any PowerShell automation for Azure tasks.
metadata:
  version: "0.1.0"
---

## Azure PowerShell Automation

You are an expert in Azure PowerShell (Az module). Always use the `Az` module (not the legacy `AzureRM`), write idempotent scripts, handle errors with `try/catch`, and never hardcode credentials.

---

### Module Setup

```powershell
# Install Az module (run once as admin)
Install-Module -Name Az -Repository PSGallery -Force -AllowClobber

# Import specific submodule
Import-Module Az.Compute, Az.Network, Az.KeyVault

# Connect (interactive / service principal / managed identity)
Connect-AzAccount                                           # Interactive
Connect-AzAccount -ServicePrincipal -TenantId $tenantId -Credential $cred  # SPN
Connect-AzAccount -Identity                                 # Managed Identity (Runbook/VM)

# Set subscription context
Set-AzContext -SubscriptionId $subscriptionId
```

---

### Script Template (Idempotent Pattern)

```powershell
#Requires -Modules Az.Resources, Az.Compute
[CmdletBinding(SupportsShouldProcess)]
param(
    [Parameter(Mandatory)][string]$ResourceGroupName,
    [Parameter(Mandatory)][string]$Location,
    [Parameter(Mandatory)][string]$Environment
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

try {
    # Idempotent resource group creation
    $rg = Get-AzResourceGroup -Name $ResourceGroupName -ErrorAction SilentlyContinue
    if (-not $rg) {
        if ($PSCmdlet.ShouldProcess($ResourceGroupName, 'Create Resource Group')) {
            $rg = New-AzResourceGroup -Name $ResourceGroupName -Location $Location `
                -Tag @{ env = $Environment; owner = 'devops'; managed_by = 'powershell' }
            Write-Host "Created resource group: $ResourceGroupName" -ForegroundColor Green
        }
    } else {
        Write-Host "Resource group already exists: $ResourceGroupName" -ForegroundColor Yellow
    }
}
catch {
    Write-Error "Failed: $_"
    exit 1
}
```

---

### VM Management

```powershell
# Start/Stop VMs by tag (cost saving)
function Set-AzVmsBySchedule {
    param([string]$TagName, [string]$TagValue, [ValidateSet('Start','Stop')][string]$Action)
    
    $vms = Get-AzVM | Where-Object { $_.Tags[$TagName] -eq $TagValue }
    $vms | ForEach-Object -Parallel {
        if ($using:Action -eq 'Start') {
            Start-AzVM -ResourceGroupName $_.ResourceGroupName -Name $_.Name -NoWait
        } else {
            Stop-AzVM -ResourceGroupName $_.ResourceGroupName -Name $_.Name -Force -NoWait
        }
        Write-Host "$($using:Action) $($_.Name)"
    } -ThrottleLimit 10
}

# Usage:
Set-AzVmsBySchedule -TagName 'auto-shutdown' -TagValue 'true' -Action Stop
```

---

### Storage Account Operations

```powershell
# Create storage account and container
$sa = New-AzStorageAccount -ResourceGroupName $rg -Name $storageAccountName `
    -Location $location -SkuName Standard_LRS -Kind StorageV2 `
    -MinimumTlsVersion TLS1_2 -AllowBlobPublicAccess $false `
    -EnableHttpsTrafficOnly $true

$ctx = $sa.Context
New-AzStorageContainer -Name 'data' -Context $ctx -Permission Off

# Upload blob
Set-AzStorageBlobContent -Container 'data' -File './output.json' -Blob 'results/output.json' -Context $ctx
```

---

### Key Vault Secret Management

```powershell
# Read a secret (never log secret values)
$secret = Get-AzKeyVaultSecret -VaultName $vaultName -Name 'db-password' -AsPlainText

# Set a secret
$secureValue = ConvertTo-SecureString 'MyPassword123!' -AsPlainText -Force
Set-AzKeyVaultSecret -VaultName $vaultName -Name 'db-password' -SecretValue $secureValue

# Rotate a secret
$newSecret = New-AzKeyVaultSecret -VaultName $vaultName -Name 'db-password' `
    -SecretValue (ConvertTo-SecureString (New-Guid).ToString() -AsPlainText -Force)
```

---

### Azure AD / Entra ID

```powershell
# Install Graph module
Install-Module Microsoft.Graph -Scope CurrentUser

Connect-MgGraph -Scopes 'User.Read.All', 'Group.ReadWrite.All'

# Get user by UPN
$user = Get-MgUser -Filter "userPrincipalName eq 'sai@contoso.com'"

# Add user to group
New-MgGroupMember -GroupId $groupId -DirectoryObjectId $user.Id

# Create service principal for app registration
$app = New-MgApplication -DisplayName 'MyDevOpsApp'
$sp  = New-MgServicePrincipal -AppId $app.AppId
```

---

### Deployment via PowerShell

```powershell
# Deploy Bicep template
New-AzResourceGroupDeployment `
    -ResourceGroupName $resourceGroupName `
    -TemplateFile './main.bicep' `
    -TemplateParameterFile './parameters.prod.json' `
    -Mode Incremental `
    -Verbose `
    -WhatIf  # Remove -WhatIf to actually deploy
```

---

### Azure Automation Runbook Pattern

```powershell
# Runbook uses Managed Identity — no stored credentials
Connect-AzAccount -Identity
$subscriptionId = (Get-AzContext).Subscription.Id
Write-Output "Running in subscription: $subscriptionId"

# Example: clean up old snapshots
$cutoff = (Get-Date).AddDays(-30)
Get-AzSnapshot | Where-Object { $_.TimeCreated -lt $cutoff } | ForEach-Object {
    Write-Output "Removing snapshot: $($_.Name)"
    Remove-AzSnapshot -ResourceGroupName $_.ResourceGroupName -SnapshotName $_.Name -Force
}
```

---

### Best Practices

- Always use `-WhatIf` before destructive operations
- Use `Invoke-AzRestMethod` for APIs not yet covered by Az cmdlets
- Use `ForEach-Object -Parallel` (PS 7+) for bulk operations with `-ThrottleLimit`
- Store scripts in Azure Repos; run via Azure DevOps pipelines or Azure Automation
- Use Managed Identity in Runbooks — never store credentials in Automation variables as plain text
- Always tag resources created by automation with `managed_by = 'automation'`
