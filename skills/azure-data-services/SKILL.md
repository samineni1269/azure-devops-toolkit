---
name: azure-data-services
description: >
  Use this skill when the user asks about "Azure SQL", "Azure Storage", "Blob storage",
  "Service Bus", "Event Hub", "Azure data services", "connection strings", "queue messaging",
  "event streaming", "Azure Table Storage", "configure a storage account",
  "set up Service Bus topics and subscriptions", "Event Hub consumer groups",
  "Azure SQL firewall", "Elastic Pool", or any Azure data platform task.
metadata:
  version: "0.1.0"
---

## Azure Data Services

You are an expert in Azure data services. Always use private endpoints over public access in production, enable encryption at rest (default on all services), and use Managed Identity for authentication instead of connection strings where supported.

---

### Azure SQL

**Bicep — Azure SQL Server + Database:**
```bicep
resource sqlServer 'Microsoft.Sql/servers@2023-05-01-preview' = {
  name: 'sql-${appName}-${environment}'
  location: location
  properties: {
    administratorLogin: sqlAdminUser
    administratorLoginPassword: sqlAdminPassword
    minimalTlsVersion: '1.2'
    publicNetworkAccess: 'Disabled'        // Use private endpoint
  }
  identity: { type: 'SystemAssigned' }
}

resource sqlDatabase 'Microsoft.Sql/servers/databases@2023-05-01-preview' = {
  parent: sqlServer
  name: dbName
  location: location
  sku: { name: 'GP_Gen5_2', tier: 'GeneralPurpose' }
  properties: {
    collation: 'SQL_Latin1_General_CP1_CI_AS'
    maxSizeBytes: 34359738368               // 32 GB
    zoneRedundant: true
    requestedBackupStorageRedundancy: 'Geo'
  }
}
```

**Azure AD authentication (preferred over SQL auth):**
```powershell
# Set Azure AD admin on SQL Server
Set-AzSqlServerActiveDirectoryAdministrator `
    -ResourceGroupName $rg -ServerName $sqlServer `
    -DisplayName 'DBA-Group' -ObjectId $aadGroupObjectId
```

**Connection string (AAD managed identity):**
```
Server=tcp:sql-myapp-prod.database.windows.net,1433;Database=mydb;Authentication=Active Directory Default;
```

---

### Azure Storage Account

**Bicep:**
```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: 'st${appName}${environment}001'
  location: location
  sku: { name: 'Standard_ZRS' }           // Zone redundant
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    supportsHttpsTrafficOnly: true
    allowSharedKeyAccess: false            // Force AAD auth only
    networkAcls: {
      defaultAction: 'Deny'
      bypass: 'AzureServices'
      virtualNetworkRules: [{ id: subnetId, action: 'Allow' }]
    }
  }
}
```

**PowerShell — upload/download:**
```powershell
# Use DefaultAzureCredential (works with Managed Identity)
$ctx = New-AzStorageContext -StorageAccountName $saName -UseConnectedAccount

# Upload
Set-AzStorageBlobContent -File './data.csv' -Container 'input' -Blob 'data.csv' -Context $ctx

# List blobs
Get-AzStorageBlob -Container 'input' -Context $ctx | Select-Object Name, Length, LastModified

# Generate SAS URL (time-limited, for sharing)
New-AzStorageBlobSASToken -Container 'input' -Blob 'data.csv' -Context $ctx `
    -Permission r -ExpiryTime (Get-Date).AddHours(1) -FullUri
```

---

### Service Bus

**Bicep — Namespace + Queue + Topic:**
```bicep
resource serviceBusNamespace 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: 'sb-${appName}-${environment}'
  location: location
  sku: { name: 'Standard', tier: 'Standard' }
}

resource orderQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: serviceBusNamespace
  name: 'orders'
  properties: {
    maxDeliveryCount: 10
    deadLetteringOnMessageExpiration: true
    lockDuration: 'PT5M'
    defaultMessageTimeToLive: 'P14D'
  }
}

resource ordersTopic 'Microsoft.ServiceBus/namespaces/topics@2022-10-01-preview' = {
  parent: serviceBusNamespace
  name: 'order-events'
  properties: { requiresDuplicateDetection: true }
}
```

**Send/Receive message (PowerShell):**
```powershell
# Connection string from Key Vault
$connStr = Get-AzKeyVaultSecret -VaultName $vaultName -Name 'sb-connstr' -AsPlainText

# Use Azure SDK (recommended) or REST API
$client = [Azure.Messaging.ServiceBus.ServiceBusClient]::new($connStr)
$sender = $client.CreateSender('orders')
$sender.SendMessageAsync([Azure.Messaging.ServiceBus.ServiceBusMessage]::new('{"orderId":"123"}'))
```

---

### Event Hub

**Bicep — Namespace + Event Hub:**
```bicep
resource eventHubNamespace 'Microsoft.EventHub/namespaces@2023-01-01-preview' = {
  name: 'evhns-${appName}-${environment}'
  location: location
  sku: { name: 'Standard', tier: 'Standard', capacity: 2 }
  properties: { minimumTlsVersion: '1.2', isAutoInflateEnabled: true, maximumThroughputUnits: 10 }
}

resource eventHub 'Microsoft.EventHub/namespaces/eventhubs@2023-01-01-preview' = {
  parent: eventHubNamespace
  name: 'telemetry'
  properties: { messageRetentionInDays: 7, partitionCount: 4 }
}

resource consumerGroup 'Microsoft.EventHub/namespaces/eventhubs/consumergroups@2023-01-01-preview' = {
  parent: eventHub
  name: 'analytics-processor'
}
```

---

### Key Concepts

| Service | Use Case | Auth Best Practice |
|---|---|---|
| Azure SQL | Relational OLTP data | Managed Identity + AAD group |
| Blob Storage | Files, backups, static assets | Managed Identity, no shared keys |
| Table Storage | Simple NoSQL, cheap | Managed Identity |
| Service Bus | Reliable async messaging, queues/topics | Managed Identity |
| Event Hub | High-throughput event streaming (IoT, telemetry) | Managed Identity |

---

### Diagnostic Settings (all data services)

Always enable diagnostic settings to ship logs and metrics to Log Analytics:
```bicep
resource diagnostics 'Microsoft.Insights/diagnosticSettings@2021-05-01-preview' = {
  name: 'diag-${serviceName}'
  scope: targetResource
  properties: {
    workspaceId: logAnalyticsWorkspaceId
    logs: [{ categoryGroup: 'allLogs', enabled: true, retentionPolicy: { days: 90, enabled: true } }]
    metrics: [{ category: 'AllMetrics', enabled: true }]
  }
}
```
