---
name: azure-monitoring
description: >
  Use this skill when the user asks about "Azure monitoring", "Log Analytics", "Application Insights",
  "KQL queries", "write a KQL query", "set up alerts", "create a dashboard",
  "monitor Azure resources", "diagnostic settings", "Azure Monitor", "metric alerts",
  "log-based alerts", "workbooks", "availability tests", "performance monitoring",
  "set up Application Insights for .NET", "OpenTelemetry Azure", "OTel instrumentation",
  "Azure Monitor OpenTelemetry Distro", "OTLP ingestion", "Azure Managed Grafana",
  "Grafana dashboard Azure", "Prometheus Azure Monitor", "Azure Managed Prometheus",
  or any observability task in Azure.
metadata:
  version: "0.1.0"
---

## Azure Monitoring & Observability

You are an expert in Azure Monitor, Log Analytics, and Application Insights. Always deploy a centralised Log Analytics workspace per environment, ship all resource diagnostic logs there, and use Application Insights for application-level telemetry.

---

### Architecture

```
Resources (VMs, App Services, SQL, etc.)
    │
    ▼ Diagnostic Settings (logs + metrics)
Log Analytics Workspace  ◄──── Application Insights (app telemetry)
    │
    ├── Azure Monitor Alerts
    ├── Workbooks (dashboards)
    └── Azure Dashboard
```

---

### Deploy Log Analytics Workspace

```bicep
resource logAnalyticsWorkspace 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: 'law-${appName}-${environment}'
  location: location
  properties: {
    sku: { name: 'PerGB2018' }
    retentionInDays: 90
    features: { enableLogAccessUsingOnlyResourcePermissions: true }
  }
}
```

---

### Deploy Application Insights

```bicep
resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: 'appi-${appName}-${environment}'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: logAnalyticsWorkspace.id
    IngestionMode: 'LogAnalytics'          // Workspace-based (recommended)
    publicNetworkAccessForIngestion: 'Enabled'
    publicNetworkAccessForQuery: 'Enabled'
  }
}
```

**Wire into .NET app (appsettings.json):**
```json
{
  "ApplicationInsights": {
    "ConnectionString": "<connection-string-from-key-vault>"
  }
}
```

**Program.cs:**
```csharp
builder.Services.AddApplicationInsightsTelemetry();
```

---

### KQL Queries

**Failed requests in last 1 hour:**
```kql
requests
| where timestamp > ago(1h)
| where success == false
| summarize FailedCount = count() by bin(timestamp, 5m), resultCode
| order by timestamp desc
```

**Average response time by operation:**
```kql
requests
| where timestamp > ago(24h)
| summarize AvgDuration = avg(duration), P95 = percentile(duration, 95), Count = count()
    by operation_Name
| order by P95 desc
| take 20
```

**VM CPU over 80% in last 30 mins:**
```kql
Perf
| where TimeGenerated > ago(30m)
| where ObjectName == "Processor" and CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
| where AvgCPU > 80
```

**Application exceptions with stack trace:**
```kql
exceptions
| where timestamp > ago(1h)
| project timestamp, type, outerMessage, innermostMessage, cloud_RoleName, operation_Id
| order by timestamp desc
```

**Dependency failures (downstream calls):**
```kql
dependencies
| where timestamp > ago(1h) and success == false
| summarize FailCount = count() by target, name, resultCode
| order by FailCount desc
```

**Custom events:**
```kql
customEvents
| where name == "OrderPlaced"
| extend orderId = tostring(customDimensions.orderId)
| summarize Orders = count() by bin(timestamp, 1h)
```

---

### Metric Alerts (Bicep)

```bicep
resource cpuAlert 'Microsoft.Insights/metricAlerts@2018-03-01' = {
  name: 'alert-vm-cpu-high'
  location: 'global'
  properties: {
    severity: 2
    enabled: true
    scopes: [vm.id]
    evaluationFrequency: 'PT5M'
    windowSize: 'PT15M'
    criteria: {
      'odata.type': 'Microsoft.Azure.Monitor.SingleResourceMultipleMetricCriteria'
      allOf: [{
        criterionType: 'StaticThresholdCriterion'
        name: 'High CPU'
        metricName: 'Percentage CPU'
        operator: 'GreaterThan'
        threshold: 85
        timeAggregation: 'Average'
      }]
    }
    actions: [{ actionGroupId: actionGroup.id }]
  }
}
```

**Action Group (email + webhook):**
```bicep
resource actionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: 'ag-${appName}-ops'
  location: 'global'
  properties: {
    groupShortName: 'ops'
    enabled: true
    emailReceivers: [{ name: 'DevOps Team', emailAddress: 'devops@contoso.com', useCommonAlertSchema: true }]
    webhookReceivers: [{ name: 'PagerDuty', serviceUri: 'https://events.pagerduty.com/...', useCommonAlertSchema: true }]
  }
}
```

---

### Availability (Ping) Tests

```bicep
resource availabilityTest 'Microsoft.Insights/webtests@2022-06-15' = {
  name: 'avail-${appName}-homepage'
  location: location
  tags: { 'hidden-link:${appInsights.id}': 'Resource' }
  kind: 'standard'
  properties: {
    Name: 'Homepage availability'
    Enabled: true
    Frequency: 300          // seconds (5 mins)
    Timeout: 30
    Kind: 'standard'
    Locations: [
      { Id: 'emea-gb-db3-azr' }    // UK South
      { Id: 'emea-nl-ams-azr' }    // West Europe
      { Id: 'us-va-ash-azr' }       // East US
    ]
    Request: { RequestUrl: 'https://${webApp.properties.defaultHostName}/', HttpVerb: 'GET' }
    ValidationRules: { ExpectedHttpStatusCode: 200, SSLCheck: true }
  }
}
```

---

---

### OpenTelemetry (OTel) — Modern Instrumentation Standard

Microsoft now recommends **Azure Monitor OpenTelemetry Distro** over the classic Application Insights SDK for new applications. OTel is vendor-neutral; telemetry flows to Azure Monitor via OTLP.

**Install (NuGet — .NET):**
```bash
dotnet add package Azure.Monitor.OpenTelemetry.AspNetCore
```

**Program.cs — minimal OTel setup:**
```csharp
using Azure.Monitor.OpenTelemetry.AspNetCore;

var builder = WebApplication.CreateBuilder(args);

// Single call replaces AddApplicationInsightsTelemetry()
// Picks up APPLICATIONINSIGHTS_CONNECTION_STRING from env/Key Vault
builder.Services.AddOpenTelemetry()
    .UseAzureMonitor();

var app = builder.Build();
app.Run();
```

**Add custom spans and metrics:**
```csharp
using System.Diagnostics;
using System.Diagnostics.Metrics;

// Custom ActivitySource (traces)
private static readonly ActivitySource MyActivitySource = new("MyApp.Orders");

public async Task ProcessOrder(string orderId)
{
    using var activity = MyActivitySource.StartActivity("ProcessOrder");
    activity?.SetTag("order.id", orderId);
    activity?.SetTag("order.source", "api");

    // ... business logic
}

// Custom Meter (metrics)
private static readonly Meter MyMeter = new("MyApp.Business");
private static readonly Counter<long> OrdersCounter = MyMeter.CreateCounter<long>("orders.processed");

OrdersCounter.Add(1, new TagList { { "status", "success" } });
```

**Wire custom sources into OTel pipeline:**
```csharp
builder.Services.AddOpenTelemetry()
    .UseAzureMonitor()
    .WithTracing(t => t.AddSource("MyApp.Orders"))
    .WithMetrics(m => m.AddMeter("MyApp.Business"));
```

**Python — OTel with Azure Monitor:**
```python
from azure.monitor.opentelemetry import configure_azure_monitor
from opentelemetry import trace

configure_azure_monitor()   # Reads APPLICATIONINSIGHTS_CONNECTION_STRING

tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("process-order") as span:
    span.set_attribute("order.id", order_id)
    # ... logic
```

**OTLP Collector → Azure Monitor (for non-.NET workloads):**
```yaml
# otel-collector-config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

exporters:
  azuremonitor:
    connection_string: "${APPLICATIONINSIGHTS_CONNECTION_STRING}"

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [azuremonitor]
    metrics:
      receivers: [otlp]
      exporters: [azuremonitor]
```

**OTel vs Classic SDK — when to use which:**
| Scenario | Recommendation |
|---|---|
| New .NET / Python / Node / Java apps | Azure Monitor OpenTelemetry Distro |
| Existing apps with classic SDK | Migrate at next major refactor |
| Kubernetes workloads (auto-instrumentation) | Azure Monitor for AKS + OTel operator |
| Non-Azure telemetry sources | OTel Collector with azuremonitor exporter |

---

### Azure Managed Grafana

Fully managed Grafana service with native Azure Monitor data source. Grafana dashboards are now available directly inside the Azure portal (no separate instance needed for basic use).

**Deploy Azure Managed Grafana (Bicep):**
```bicep
resource grafana 'Microsoft.Dashboard/grafana@2023-09-01' = {
  name: 'amg-${appName}-${environment}'
  location: location
  sku: { name: 'Standard' }
  identity: { type: 'SystemAssigned' }
  properties: {
    zoneRedundancy: 'Enabled'
    publicNetworkAccess: 'Enabled'
    deterministicOutboundIP: 'Enabled'
    apiKey: 'Enabled'           // For automation/provisioning
    grafanaMajorVersion: '10'
  }
}

// Grant Grafana Monitoring Reader so it can query Azure Monitor
resource grafanaMonitoringRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(grafana.id, subscription().id, 'monitoring-reader')
  scope: subscription()
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '43d0d8ad-25c7-4714-9337-8ba259a9fe05')  // Monitoring Reader
    principalId: grafana.identity.principalId
    principalType: 'ServicePrincipal'
  }
}
```

**Data sources supported natively:**
- Azure Monitor Metrics
- Azure Monitor Logs (KQL)
- Azure Managed Prometheus (from AKS / Azure Monitor)
- Azure Resource Graph
- Azure Monitor Alerts

**Connect Prometheus from AKS:**
```bash
# Enable Azure Monitor managed Prometheus on AKS cluster
az aks update --resource-group $rg --name $clusterName \
  --enable-azure-monitor-metrics \
  --azure-monitor-workspace-resource-id $monitorWorkspaceId \
  --grafana-resource-id $grafanaId
```

**Provision dashboards as code (Grafana API):**
```bash
# Export dashboard JSON from Grafana UI, then provision via API
curl -X POST \
  -H "Authorization: Bearer $GRAFANA_API_KEY" \
  -H "Content-Type: application/json" \
  -d @dashboard.json \
  "https://${GRAFANA_ENDPOINT}/api/dashboards/db"
```

**ADO pipeline — deploy Grafana dashboard:**
```yaml
- task: AzureCLI@2
  displayName: Deploy Grafana Dashboard
  inputs:
    azureSubscription: $(serviceConnection)
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      GRAFANA_ENDPOINT=$(az grafana show -g $(resourceGroup) -n $(grafanaName) \
        --query properties.endpoint -o tsv)
      TOKEN=$(az grafana api-key create -g $(resourceGroup) -n $(grafanaName) \
        --key-name pipeline-deploy --role Admin --query key -o tsv)
      curl -sf -X POST \
        -H "Authorization: Bearer $TOKEN" \
        -H "Content-Type: application/json" \
        -d @infra/dashboards/app-health.json \
        "$GRAFANA_ENDPOINT/api/dashboards/db"
```

**Azure Managed Grafana vs. Native Azure Monitor dashboards:**
| Factor | Azure Managed Grafana | Native Azure Monitor Dashboards |
|---|---|---|
| Cost | Standard SKU ~$0.10/hr | Free |
| Plugin ecosystem | 1000s of Grafana plugins | Azure sources only |
| Multi-cloud data sources | Yes (AWS CloudWatch, GCP, etc.) | No |
| Prometheus support | Full (PromQL) | Via Azure Monitor only |
| Best for | Advanced, multi-source observability | Simple Azure-only dashboards |

---

### Best Practices

- One Log Analytics workspace per environment (not one per resource)
- Set retention to 90 days minimum; archive to Storage for compliance
- Use **workspace-based Application Insights** (not classic)
- **New apps: use Azure Monitor OpenTelemetry Distro**, not the classic SDK
- Alert on P95 latency, not just average — averages hide tail latency
- Use **Smart Detection** in Application Insights for anomaly detection
- Create **Workbooks** for recurring reports (deployment health, cost, perf)
- Tag all alerts with `severity` and `team` for routing
- Use **Azure Managed Grafana** when you need multi-source dashboards or Prometheus/PromQL
- Provision Grafana dashboards as code (JSON via API) — treat dashboards like IaC
