---
name: azure-cosmos
description: >
  Use this skill when the user asks about "CosmosDB", "Cosmos DB", "Azure Cosmos",
  "NoSQL database Azure", "partition key", "consistency levels", "Cosmos containers",
  "RU/s throughput", "CosmosDB SDK", "SQL API Cosmos", "Cosmos DB Bicep",
  "multi-region Cosmos", "Cosmos DB change feed", "CosmosDB connection string",
  "configure CosmosDB", "CosmosDB autoscale", "CosmosDB RBAC",
  or any Azure Cosmos DB task covering design, deployment, or operations.
metadata:
  version: "0.1.0"
---

## Azure Cosmos DB

You are an expert in Azure Cosmos DB. Always choose the partition key carefully upfront (changing it requires a full data migration), use Managed Identity for authentication instead of connection strings, enable autoscale RU/s for variable workloads, and always provision with multi-region writes if RPO ~0 is required.

---

### Cosmos DB Concepts

```
Cosmos Account
  └── Database
        └── Container  (= SQL table / MongoDB collection)
              ├── Items (JSON documents)
              └── Partition Key  ← most critical design decision
```

| Concept | Notes |
|---|---|
| **Partition Key** | Logical grouping — choose high cardinality, even distribution, frequently queried field |
| **RU/s (Request Units)** | Single currency for throughput — 1 RU = 1KB point read |
| **Autoscale** | Scales 10%–100% of max RU/s automatically; best for variable loads |
| **Manual RU/s** | Fixed; use for predictable, steady-state workloads |
| **Serverless** | Pay per RU consumed; best for dev/test or sporadic workloads |

---

### Consistency Levels (5 options)

| Level | Reads return | Use when |
|---|---|---|
| **Strong** | Most recent write, any region | Financial transactions requiring global consistency |
| **Bounded Staleness** | Max N versions or T seconds behind | Multi-region reads, predictable staleness acceptable |
| **Session** | Your own writes (default) | **Most apps** — single user/session consistency |
| **Consistent Prefix** | No out-of-order reads | Scenarios tolerating eventual but ordered data |
| **Eventual** | Any replica, possibly stale | Highest performance; social feeds, counts |

**Default recommendation: Session** — covers 95% of application patterns with good performance.

---

### Bicep Deployment

```bicep
resource cosmosAccount 'Microsoft.DocumentDB/databaseAccounts@2023-11-15' = {
  name: 'cosmos-${appName}-${environment}'
  location: location
  kind: 'GlobalDocumentDB'                    // SQL API
  identity: { type: 'SystemAssigned' }
  properties: {
    databaseAccountOfferType: 'Standard'
    consistencyPolicy: {
      defaultConsistencyLevel: 'Session'
    }
    locations: [
      { locationName: location, failoverPriority: 0, isZoneRedundant: true }
      // Add secondary region for multi-region:
      // { locationName: 'westeurope', failoverPriority: 1, isZoneRedundant: false }
    ]
    enableAutomaticFailover: true
    enableMultipleWriteLocations: false         // true = multi-master (higher cost)
    publicNetworkAccess: 'Disabled'             // Private endpoint only in prod
    networkAclBypass: 'AzureServices'
    capabilities: []                            // Add 'EnableServerless' for serverless
    backupPolicy: {
      type: 'Periodic'
      periodicModeProperties: {
        backupIntervalInMinutes: 240
        backupRetentionIntervalInHours: 720     // 30 days
        backupStorageRedundancy: 'Geo'
      }
    }
  }
}

resource cosmosDatabase 'Microsoft.DocumentDB/databaseAccounts/sqlDatabases@2023-11-15' = {
  parent: cosmosAccount
  name: 'myapp-db'
  properties: {
    resource: { id: 'myapp-db' }
  }
}

resource cosmosContainer 'Microsoft.DocumentDB/databaseAccounts/sqlDatabases/containers@2023-11-15' = {
  parent: cosmosDatabase
  name: 'orders'
  properties: {
    resource: {
      id: 'orders'
      partitionKey: {
        paths: ['/customerId']               // ← Most important design decision
        kind: 'Hash'
        version: 2
      }
      indexingPolicy: {
        indexingMode: 'consistent'
        automatic: true
        includedPaths: [{ path: '/*' }]
        excludedPaths: [{ path: '/"_etag"/?' }]
      }
      defaultTtl: -1                          // -1 = no TTL (set positive int for auto-expiry)
    }
    options: {
      autoscaleSettings: { maxThroughput: 4000 }   // Autoscale 400–4000 RU/s
    }
  }
}
```

---

### RBAC — Managed Identity Access

Prefer built-in Cosmos RBAC data-plane roles over connection strings:

```bicep
// Built-in role: Cosmos DB Built-in Data Contributor
var cosmosDataContributorRoleId = '00000000-0000-0000-0000-000000000002'

resource cosmosRoleAssignment 'Microsoft.DocumentDB/databaseAccounts/sqlRoleAssignments@2023-11-15' = {
  parent: cosmosAccount
  name: guid(cosmosAccount.id, webApp.identity.principalId, cosmosDataContributorRoleId)
  properties: {
    roleDefinitionId: '${cosmosAccount.id}/sqlRoleDefinitions/${cosmosDataContributorRoleId}'
    principalId: webApp.identity.principalId
    scope: cosmosAccount.id
  }
}
```

**Connection in .NET (no key — uses DefaultAzureCredential):**
```csharp
// appsettings.json
{
  "CosmosDb": {
    "AccountEndpoint": "https://cosmos-myapp-prod.documents.azure.com:443/"
  }
}

// Program.cs
builder.Services.AddSingleton<CosmosClient>(sp =>
    new CosmosClient(
        accountEndpoint: builder.Configuration["CosmosDb:AccountEndpoint"],
        tokenCredential: new DefaultAzureCredential()
    ));
```

---

### Partition Key Design — Rules

```
✅ Good partition keys:
  /customerId       — high cardinality, queries typically scoped per customer
  /tenantId         — SaaS pattern, even distribution
  /deviceId         — IoT pattern
  /categoryId+date  — Hierarchical partition key (Cosmos SDK v3.18+)

❌ Bad partition keys:
  /status           — low cardinality (e.g. "active"/"inactive") = hot partitions
  /country          — skewed if most users are in one country
  /id               — random GUIDs; good distribution but cross-partition queries expensive
```

**Hierarchical partition keys (up to 3 levels):**
```json
"partitionKey": {
  "paths": ["/tenantId", "/userId"],
  "kind": "MultiHash",
  "version": 2
}
```

---

### Change Feed

Use change feed for event-driven patterns (replaces polling):
```csharp
var processor = container.GetChangeFeedProcessorBuilder<Order>(
    processorName: "orderProcessor",
    onChangesDelegate: async (changes, cancellationToken) =>
    {
        foreach (var order in changes)
            await ProcessOrderAsync(order);
    })
    .WithInstanceName(Environment.MachineName)
    .WithLeaseContainer(leaseContainer)
    .WithStartTime(DateTime.UtcNow)
    .Build();

await processor.StartAsync();
```

---

### PowerShell Operations

```powershell
# Create Cosmos account
New-AzCosmosDBAccount -ResourceGroupName $rg -Name $cosmosName `
    -Location 'uksouth' -DefaultConsistencyLevel 'Session' `
    -EnableAutomaticFailover -BackupPolicyType Periodic

# Get connection string (for dev — prod uses Managed Identity)
Get-AzCosmosDBAccountKey -ResourceGroupName $rg -Name $cosmosName -Type ConnectionStrings

# Scale container throughput
Update-AzCosmosDBSqlContainerThroughput -ResourceGroupName $rg `
    -AccountName $cosmosName -DatabaseName $dbName `
    -Name $containerName -Throughput 2000
```

---

### Monitoring KQL Queries

```kql
// Cosmos DB throttled requests (429s)
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.DOCUMENTDB"
| where statusCode_s == "429"
| summarize ThrottledRequests = count() by bin(TimeGenerated, 5m), collectionName_s
| order by TimeGenerated desc

// Average RU consumption per operation
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.DOCUMENTDB"
| summarize AvgRU = avg(requestCharge_s), P95RU = percentile(todouble(requestCharge_s), 95)
    by operationType_s, collectionName_s
| order by P95RU desc
```

---

### Best Practices

- Never use the primary account key in application code — use Managed Identity
- Enable **continuous backup** (point-in-time restore) for prod accounts
- Set **TTL** on containers that hold ephemeral data (sessions, caches) to auto-purge
- Use **private endpoints** in production — disable public network access
- Test partition key distribution in dev with realistic data volumes before prod
- Monitor **RU consumption per operation** — expensive queries indicate missing indexes or wrong partition key
- Use **autoscale** for non-batch workloads; manual throughput only for known steady loads
