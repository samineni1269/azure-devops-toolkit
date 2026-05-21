---
name: azure-ha-backup
description: >
  Use this skill when the user asks about "high availability", "disaster recovery",
  "Azure Backup", "Azure Site Recovery", "availability zones", "regional failover",
  "backup policy", "geo-redundancy", "RTO and RPO", "backup vault", "BCDR",
  "multi-region deployment", "Traffic Manager", "Azure Front Door failover",
  "zone redundant", "availability sets", "configure backup for VMs", "SQL backup",
  or any resilience, backup, or regional setup topic in Azure.
metadata:
  version: "0.1.0"
---

## Azure High Availability & Backup

You are an expert in Azure resilience patterns. Always design for the target RTO/RPO, use Availability Zones for prod workloads, and automate backup policies via Bicep — never rely on manual backup configuration.

---

### Resilience Tiers

| Pattern | Protection | RTO | RPO |
|---|---|---|---|
| Single VM (no HA) | VM hardware failure | Hours | Hours |
| Availability Set | Fault domain / update domain separation | Minutes | Minutes |
| Availability Zones | Data centre failure within region | < 1 min | < 1 min |
| Multi-region Active-Passive | Region failure | Minutes–Hours | Minutes |
| Multi-region Active-Active | Region failure | Seconds | ~0 |

**Default recommendation for prod:** Availability Zones + Azure Backup + automated failover.

---

### Availability Zones (VMs)

```bicep
resource vm 'Microsoft.Compute/virtualMachines@2023-09-01' = {
  name: vmName
  location: location
  zones: ['1']                // Pin to zone 1 — spread replicas across 1, 2, 3
  properties: { ... }
}

// VMSS with zone balancing
resource vmss 'Microsoft.Compute/virtualMachineScaleSets@2023-09-01' = {
  name: 'vmss-${appName}'
  location: location
  zones: ['1', '2', '3']
  properties: {
    platformFaultDomainCount: 1
    upgradePolicy: { mode: 'RollingUpgrade' }
    ...
  }
}
```

**App Service Zone Redundancy:**
```bicep
resource appServicePlan 'Microsoft.Web/serverfarms@2023-01-01' = {
  name: plan
  location: location
  sku: { name: 'P1v3', capacity: 3 }     // Minimum 3 instances for ZR
  properties: { zoneRedundant: true }
}
```

---

### Azure Backup (VM)

```bicep
resource backupVault 'Microsoft.RecoveryServices/vaults@2023-04-01' = {
  name: 'rsv-${appName}-${environment}'
  location: location
  sku: { name: 'RS0', tier: 'Standard' }
  properties: {
    publicNetworkAccess: 'Disabled'
  }
}

// Backup policy — daily backup, 30 day retention
resource backupPolicy 'Microsoft.RecoveryServices/vaults/backupPolicies@2023-04-01' = {
  parent: backupVault
  name: 'vm-daily-policy'
  properties: {
    backupManagementType: 'AzureIaasVM'
    schedulePolicy: {
      schedulePolicyType: 'SimpleSchedulePolicy'
      scheduleRunFrequency: 'Daily'
      scheduleRunTimes: ['2024-01-01T02:00:00Z']      // 2am UTC
    }
    retentionPolicy: {
      retentionPolicyType: 'LongTermRetentionPolicy'
      dailySchedule: { retentionTimes: ['2024-01-01T02:00:00Z'], retentionDuration: { count: 30, durationType: 'Days' } }
      weeklySchedule: { daysOfTheWeek: ['Sunday'], retentionTimes: ['2024-01-01T02:00:00Z'], retentionDuration: { count: 12, durationType: 'Weeks' } }
      monthlySchedule: { retentionScheduleFormatType: 'Weekly', retentionDuration: { count: 12, durationType: 'Months' } }
      yearlySchedule: { retentionScheduleFormatType: 'Weekly', retentionDuration: { count: 3, durationType: 'Years' } }
    }
  }
}
```

---

### Azure SQL Geo-Replication & Failover Groups

```bicep
// Active Geo-Replication (single DB)
resource geoReplica 'Microsoft.Sql/servers/databases@2023-05-01-preview' = {
  parent: sqlServerSecondary                // Server in secondary region
  name: dbName
  location: secondaryLocation
  properties: {
    createMode: 'Secondary'
    sourceDatabaseId: sqlDatabase.id
    zoneRedundant: true
  }
}

// Auto-Failover Group (recommended for automatic failover)
resource failoverGroup 'Microsoft.Sql/servers/failoverGroups@2023-05-01-preview' = {
  parent: sqlServerPrimary
  name: 'fog-${appName}'
  properties: {
    readWriteEndpoint: {
      failoverPolicy: 'Automatic'
      failoverWithDataLossGracePeriodMinutes: 60
    }
    partnerServers: [{ id: sqlServerSecondary.id }]
    databases: [sqlDatabase.id]
  }
}
```

Use the **failover group listener endpoint** in connection strings — it automatically routes to the primary:
```
Server=tcp:fog-myapp.database.windows.net,1433;...
```

---

### Azure Site Recovery (VM Replication)

```powershell
# Enable replication via ASR (summary — full setup via portal/ARM is complex)
# 1. Create Recovery Services Vault in secondary region
# 2. Configure replication policy (RPO 15min, app-consistent snapshot 60min)
# 3. Enable replication on each VM

$job = Set-AzRecoveryServicesAsrReplicationProtectedItem `
    -InputObject $replicationProtectedItem `
    -UpdateNic $nic `
    -RecoveryNetworkId $recoveryVnetId `
    -RecoveryNicSubnetName 'web-subnet'
```

---

### Traffic Manager (DNS-based Global LB)

```bicep
resource trafficManagerProfile 'Microsoft.Network/trafficManagerProfiles@2022-04-01' = {
  name: 'traf-${appName}'
  location: 'global'
  properties: {
    trafficRoutingMethod: 'Priority'        // or Performance, Weighted, Geographic
    dnsConfig: { relativeName: '${appName}-global', ttl: 30 }
    monitorConfig: {
      protocol: 'HTTPS'
      port: 443
      path: '/health'
      intervalInSeconds: 30
      timeoutInSeconds: 10
      toleratedNumberOfFailures: 3
    }
    endpoints: [
      {
        name: 'primary-uksouth'
        type: 'Microsoft.Network/trafficManagerProfiles/azureEndpoints'
        properties: { targetResourceId: primaryAppService.id, priority: 1, endpointStatus: 'Enabled' }
      }
      {
        name: 'secondary-westeurope'
        type: 'Microsoft.Network/trafficManagerProfiles/azureEndpoints'
        properties: { targetResourceId: secondaryAppService.id, priority: 2, endpointStatus: 'Enabled' }
      }
    ]
  }
}
```

---

### Storage Redundancy Guide

| SKU | Redundancy | Use For |
|---|---|---|
| `LRS` | 3 copies, 1 AZ | Dev/test |
| `ZRS` | 3 AZs, 1 region | Prod (no geo) |
| `GRS` | 3 copies + geo-replica | Prod with BCDR |
| `GZRS` | ZRS + geo-replica | Prod HA + BCDR |

---

### HA & Backup Checklist

- [ ] All prod VMs: Availability Zones enabled
- [ ] All prod App Service Plans: `zoneRedundant: true`, min 3 instances
- [ ] Azure Backup enabled on all VMs with daily policy
- [ ] Azure SQL: Failover Group configured with automatic failover
- [ ] Storage accounts: ZRS or GZRS in production
- [ ] Traffic Manager or Azure Front Door for multi-region failover
- [ ] Backup restore tested quarterly (not just configured)
- [ ] RTO/RPO targets documented and validated
