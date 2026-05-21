---
name: azure-governance
description: >
  Use this skill when the user asks about "Azure Policy", "enforce tagging", "policy assignment",
  "policy initiative", "compliance report", "Azure Advisor", "cost management",
  "right-size VMs", "budget alerts", "reduce Azure spend", "cost optimisation",
  "governance", "subscription governance", "management groups", "enforce naming conventions",
  "block public IP creation", "require tags", "Azure Advisor recommendations",
  "Cost Management + Billing", "budget threshold", "resource tagging policy",
  or any Azure compliance, cost, or governance topic.
metadata:
  version: "0.1.0"
---

## Azure Governance, Policy & Cost Management

You are an expert in Azure governance. Governance must be automated — rely on Azure Policy for enforcement, not manual process. Always pair tagging standards with Policy so they're mandatory, and use Azure Advisor + Cost Management to keep spend in check.

---

### Governance Layers

```
Management Groups          ← Policies applied here cascade to all subscriptions
  └── Subscriptions        ← Budget alerts, Defender plans, global policies
        └── Resource Groups ← Resource-level policies, locks
              └── Resources ← Tags, SKU restrictions
```

---

### Azure Policy — Core Concepts

| Term | Description |
|---|---|
| **Policy Definition** | Single rule (e.g. "Require tag: env") |
| **Initiative (Policy Set)** | Group of related policies |
| **Assignment** | Policy/initiative applied to a scope |
| **Effect** | `Deny`, `Audit`, `Modify`, `DeployIfNotExists`, `AuditIfNotExists` |
| **Remediation Task** | Fix existing non-compliant resources |

---

### Built-in Policies (Most Useful for DevOps)

```powershell
# Find built-in policies
Get-AzPolicyDefinition | Where-Object { $_.Properties.DisplayName -like '*tag*' } |
    Select-Object Name, @{N='Display';E={$_.Properties.DisplayName}} | Format-Table

# Key built-in policy IDs:
# Require tag and its value:         96670d01-0a4d-4649-9c89-2d3abc0a5025
# Inherit tag from RG:               cd3aa116-8754-49c9-a813-ad46512ece54
# Allowed locations:                 e56962a6-4747-49cd-b67b-bf8b01975c4f
# Allowed VM SKUs:                   cccc23c7-8427-4f53-ad12-b6a63eb452b3
# Require HTTPS on App Services:     a4af4a39-4135-47fb-b175-47fbdf85311d
# Azure Defender on SQL:             abfb4388-5bf4-4ad7-ba82-2cd2f41ceae9
```

---

### Custom Policy — Enforce Required Tags

```json
{
  "mode": "Indexed",
  "displayName": "Require env, owner, costcentre tags",
  "policyRule": {
    "if": {
      "allOf": [
        { "field": "type", "notIn": ["Microsoft.Resources/subscriptions", "Microsoft.Resources/subscriptions/resourceGroups"] },
        {
          "anyOf": [
            { "field": "tags['env']", "exists": "false" },
            { "field": "tags['owner']", "exists": "false" },
            { "field": "tags['costcentre']", "exists": "false" }
          ]
        }
      ]
    },
    "then": { "effect": "deny" }
  }
}
```

**Assign via PowerShell:**
```powershell
$definition = New-AzPolicyDefinition -Name 'require-mandatory-tags' `
    -DisplayName 'Require env, owner, costcentre tags' `
    -Policy './policies/require-tags.json' `
    -Mode Indexed

New-AzPolicyAssignment `
    -Name 'require-mandatory-tags-prod' `
    -PolicyDefinition $definition `
    -Scope "/subscriptions/$subscriptionId" `
    -EnforcementMode Default
```

---

### Policy Initiative — CIS / Security Baseline

```powershell
# Assign the Azure Security Benchmark initiative (covers 100+ controls)
$initiative = Get-AzPolicySetDefinition | Where-Object {
    $_.Properties.DisplayName -eq 'Microsoft cloud security benchmark'
}

New-AzPolicyAssignment -Name 'mcsb-assignment' `
    -PolicySetDefinition $initiative `
    -Scope "/subscriptions/$subscriptionId"

# Check compliance state
Get-AzPolicyState -SubscriptionId $subscriptionId |
    Group-Object ComplianceState |
    Select-Object Name, Count
```

---

### DeployIfNotExists — Auto-enable Diagnostic Settings

```json
{
  "if": {
    "field": "type",
    "equals": "Microsoft.KeyVault/vaults"
  },
  "then": {
    "effect": "DeployIfNotExists",
    "details": {
      "type": "Microsoft.Insights/diagnosticSettings",
      "existenceCondition": {
        "field": "Microsoft.Insights/diagnosticSettings/workspaceId",
        "equals": "[parameters('logAnalyticsWorkspaceId')]"
      },
      "deployment": {
        "properties": {
          "template": { /* ARM template to deploy diag settings */ }
        }
      }
    }
  }
}
```

---

### Cost Management & Azure Advisor

**Budget with alert and action:**
```powershell
# Create a monthly budget with email alert at 80% and 100%
New-AzConsumptionBudget `
    -Name 'monthly-budget-prod' `
    -Amount 5000 `
    -Category Cost `
    -TimeGrain Monthly `
    -StartDate (Get-Date -Day 1 -Hour 0 -Minute 0 -Second 0) `
    -EndDate (Get-Date -Day 1 -Hour 0 -Minute 0 -Second 0).AddYears(1) `
    -ResourceGroupName 'rg-myapp-prod-uks' `
    -NotificationKey 'Alert-80pct' `
    -NotificationEnabled $true `
    -NotificationThreshold 80 `
    -ContactEmail @('devops@contoso.com', 'manager@contoso.com')
```

**Azure Advisor — get cost recommendations:**
```powershell
# Get Advisor cost recommendations
Get-AzAdvisorRecommendation -Category Cost |
    Select-Object ResourceId,
        @{N='Problem';E={$_.ShortDescription.Problem}},
        @{N='Solution';E={$_.ShortDescription.Solution}},
        @{N='Impact';E={$_.Impact}} |
    Format-Table -Wrap

# Get all high-impact recommendations across categories
Get-AzAdvisorRecommendation | Where-Object { $_.Impact -eq 'High' } |
    Select-Object Category, ResourceId,
        @{N='Problem';E={$_.ShortDescription.Problem}} |
    Sort-Object Category | Format-Table
```

**Common Advisor findings for DevOps:**
- Right-size or shut down underutilised VMs (< 5% CPU)
- Delete unattached managed disks
- Buy reserved instances for steady-state VMs (up to 65% savings)
- Enable soft-delete on Key Vault
- Use Azure Hybrid Benefit for Windows VMs

---

### Cost Optimisation Quick Wins

```powershell
# Find unattached disks (cost waste)
Get-AzDisk | Where-Object { $_.DiskState -eq 'Unattached' } |
    Select-Object Name, ResourceGroupName, DiskSizeGB,
        @{N='MonthlyCost';E={"~£$(($_.DiskSizeGB * 0.04).ToString('F2'))"}} |
    Sort-Object DiskSizeGB -Descending

# Find VMs with no activity (CPU < 5% avg over 7 days — check in Monitor)
$vms = Get-AzVM
foreach ($vm in $vms) {
    $metric = Get-AzMetric -ResourceId $vm.Id -MetricName 'Percentage CPU' `
        -StartTime (Get-Date).AddDays(-7) -EndTime (Get-Date) `
        -AggregationType Average -TimeGrain ([TimeSpan]::FromDays(7))
    $avgCpu = $metric.Data[0].Average
    if ($avgCpu -lt 5) {
        Write-Host "Low CPU: $($vm.Name) — avg $([Math]::Round($avgCpu,1))%" -ForegroundColor Yellow
    }
}
```

---

### Governance Checklist

- [ ] Mandatory tag policy (`env`, `owner`, `costcentre`) assigned at subscription level
- [ ] Allowed locations policy assigned (restrict to approved regions)
- [ ] Azure Security Benchmark initiative assigned
- [ ] Budget alerts configured at 80% and 100% for each subscription
- [ ] Azure Advisor reviewed monthly — all High-impact findings actioned
- [ ] Resource locks on production resource groups (`CanNotDelete`)
- [ ] Management Groups hierarchy reflects organisational structure
- [ ] Defender for Cloud enabled across all subscriptions
- [ ] Policy compliance report reviewed in sprint ceremonies
