---
name: azure-functions
description: >
  Use this skill when the user asks about "Azure Functions", "Function App",
  "serverless Azure", "write an Azure Function", "HTTP trigger", "timer trigger",
  "Service Bus trigger", "Event Hub trigger", "Blob trigger", "Queue trigger",
  "Cosmos DB trigger", "Durable Functions", "orchestrator function", "activity function",
  "fan-out fan-in", "function chaining", "human interaction pattern", "Flex Consumption plan",
  "Premium plan Functions", "isolated worker model", "in-process Functions",
  "Azure Functions Bicep", "deploy Function App", "Function App slots", "staging slot",
  "slot swap Functions", "Function App CI/CD", "Azure Functions managed identity",
  "Key Vault reference Functions", "Function App settings", "Function App scaling",
  "cold start Functions", "always ready instances", "Azure Functions monitoring",
  "function timeout", "durable entity", or any Azure Functions development or deployment topic.
metadata:
  version: "0.1.0"
---

## Azure Functions — Serverless & Event-Driven Compute

You are an expert in Azure Functions. Always use the **isolated worker model** for .NET (in-process is retiring November 2026), use **Flex Consumption** as the default hosting plan for new serverless workloads, and never store secrets in app settings directly — use Key Vault references with managed identity.

---

### Hosting Plans — Pick the Right One

| Plan | Cold Starts | VNet Integration | Scaling | Best For |
|---|---|---|---|---|
| **Flex Consumption** ✅ Recommended | Low (always-ready optional) | Yes | 0 to 1000+ instances, per-instance billing | New serverless workloads — default choice |
| **Consumption (Legacy)** | Higher | No | 0 to 200 instances | Existing apps only — migrate to Flex |
| **Premium** | None (pre-warmed) | Yes | min 1 instance always running | Low-latency, long-running, VNet-only targets |
| **App Service Plan** | None | Yes | Fixed or autoscale | Co-hosting with App Service, predictable load |

**Rule:** Start with Flex Consumption. Move to Premium only if you need guaranteed sub-second cold starts or always-on VNet connectivity with no scale-to-zero.

---

### Deploy Function App (Bicep — Flex Consumption)

```bicep
param appName string
param location string = resourceGroup().location
param environment string

var funcAppName = 'func-${appName}-${environment}'
var storageName = 'st${replace(appName, '-', '')}${environment}'

// Dedicated storage account for Functions (best practice — not shared)
resource funcStorage 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageName
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    supportsHttpsTrafficOnly: true
  }
}

// App Service Plan — Flex Consumption (FlexConsumption SKU)
resource flexPlan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: 'asp-${appName}-${environment}'
  location: location
  kind: 'functionapp'
  sku: {
    name: 'FC1'
    tier: 'FlexConsumption'
  }
  properties: {
    reserved: true    // Linux required for Flex Consumption
  }
}

// Function App
resource funcApp 'Microsoft.Web/sites@2023-12-01' = {
  name: funcAppName
  location: location
  kind: 'functionapp,linux'
  identity: { type: 'SystemAssigned' }    // Managed identity — no stored secrets
  properties: {
    serverFarmId: flexPlan.id
    functionAppConfig: {
      deployment: {
        storage: {
          type: 'blobContainer'
          value: '${funcStorage.properties.primaryEndpoints.blob}deployments'
          authentication: { type: 'SystemAssignedIdentity' }
        }
      }
      scaleAndConcurrency: {
        maximumInstanceCount: 100
        instanceMemoryMB: 2048
        alwaysReadyInstances: [
          { name: 'http', instanceCount: 2 }    // Keep 2 HTTP instances warm
        ]
      }
      runtime: { name: 'dotnet-isolated', version: '8.0' }
    }
    siteConfig: {
      appSettings: [
        { name: 'FUNCTIONS_EXTENSION_VERSION', value: '~4' }
        { name: 'AzureWebJobsStorage__accountName', value: funcStorage.name }
        // Key Vault references — no plain-text secrets in settings
        { name: 'ServiceBusConnection__fullyQualifiedNamespace', value: '@Microsoft.KeyVault(SecretUri=${keyVault.properties.vaultUri}secrets/ServiceBusNamespace/)' }
      ]
    }
  }
}

// Grant Function App managed identity access to its storage
resource storageBlobRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(funcStorage.id, funcApp.id, 'storage-blob-contributor')
  scope: funcStorage
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')  // Storage Blob Data Contributor
    principalId: funcApp.identity.principalId
    principalType: 'ServicePrincipal'
  }
}
```

---

### Triggers Reference

| Trigger | When It Fires | Common Use |
|---|---|---|
| `HttpTrigger` | Inbound HTTP request | APIs, webhooks |
| `TimerTrigger` | CRON schedule | Scheduled jobs, cleanup |
| `ServiceBusTrigger` | Message on queue/topic | Async processing, decoupling |
| `EventHubTrigger` | Event on Event Hub | Stream processing, telemetry ingestion |
| `BlobTrigger` | New/updated blob in storage | File processing, image resize |
| `QueueTrigger` | Message in Storage Queue | Simple job queue |
| `CosmosDBTrigger` | Change feed on Cosmos container | Event sourcing, data sync |
| `EventGridTrigger` | Event Grid event | Cross-service integration |
| `DurableOrchestrationTrigger` | Durable orchestration start | Multi-step workflows |

---

### .NET Isolated Worker — Function Examples

**HTTP Trigger (REST API):**
```csharp
// Program.cs — isolated worker setup
var host = new HostBuilder()
    .ConfigureFunctionsWebApplication()   // Use ASP.NET Core integration
    .ConfigureServices(services =>
    {
        services.AddApplicationInsightsTelemetryWorkerService();
        services.ConfigureFunctionsApplicationInsights();
        // Register your services — full DI support in isolated model
        services.AddSingleton<IOrderService, OrderService>();
    })
    .Build();

host.Run();

// OrderFunction.cs
public class OrderFunction
{
    private readonly IOrderService _orderService;
    private readonly ILogger<OrderFunction> _logger;

    public OrderFunction(IOrderService orderService, ILogger<OrderFunction> logger)
    {
        _orderService = orderService;
        _logger = logger;
    }

    [Function("CreateOrder")]
    public async Task<HttpResponseData> CreateOrder(
        [HttpTrigger(AuthorizationLevel.Function, "post", Route = "orders")] HttpRequestData req)
    {
        var order = await req.ReadFromJsonAsync<CreateOrderRequest>();
        if (order is null)
            return req.CreateResponse(HttpStatusCode.BadRequest);

        var result = await _orderService.CreateAsync(order);

        var response = req.CreateResponse(HttpStatusCode.Created);
        await response.WriteAsJsonAsync(result);
        return response;
    }
}
```

**Timer Trigger (scheduled job):**
```csharp
public class CleanupFunction
{
    [Function("DailyCleanup")]
    public async Task Run(
        [TimerTrigger("0 0 2 * * *")] TimerInfo timer,   // 2am daily
        FunctionContext context)
    {
        var logger = context.GetLogger<CleanupFunction>();
        logger.LogInformation("Daily cleanup started at {Time}", DateTime.UtcNow);

        // CRON format: {seconds} {minutes} {hours} {day} {month} {weekday}
        // "0 0 2 * * *" = 2:00:00 AM every day
    }
}
```

**Service Bus Trigger (message processing):**
```csharp
public class OrderProcessorFunction
{
    [Function("ProcessOrder")]
    public async Task Run(
        [ServiceBusTrigger("orders", Connection = "ServiceBusConnection")] ServiceBusReceivedMessage message,
        ServiceBusMessageActions messageActions)
    {
        var order = message.Body.ToObjectFromJson<Order>();

        try
        {
            await ProcessOrderAsync(order);
            await messageActions.CompleteMessageAsync(message);   // Remove from queue
        }
        catch (TransientException ex)
        {
            // Let the message retry (abandon = goes back to queue)
            await messageActions.AbandonMessageAsync(message);
        }
        catch (PoisonException ex)
        {
            // Dead-letter after max retries exceeded
            await messageActions.DeadLetterMessageAsync(message, "ProcessingFailed", ex.Message);
        }
    }
}
```

**Blob Trigger (file processing):**
```csharp
public class ImageProcessorFunction
{
    [Function("ProcessImage")]
    [BlobOutput("thumbnails/{name}", Connection = "AzureWebJobsStorage")]
    public async Task<byte[]> Run(
        [BlobTrigger("uploads/{name}", Connection = "AzureWebJobsStorage")] Stream imageStream,
        string name,
        FunctionContext context)
    {
        var logger = context.GetLogger<ImageProcessorFunction>();
        logger.LogInformation("Processing image: {Name}", name);

        return await ResizeImageAsync(imageStream, 200, 200);   // Output binding writes thumbnail
    }
}
```

---

### Durable Functions — Multi-Step Workflows

Durable Functions extend Azure Functions with stateful, long-running orchestrations. Use when you need chaining, fan-out/fan-in, or human approval steps.

**Pattern 1 — Function Chaining:**
```csharp
// Orchestrator — runs sequentially, guaranteed order
[Function("OrderOrchestrator")]
public static async Task<string> OrderOrchestrator(
    [OrchestrationTrigger] TaskOrchestrationContext context)
{
    var orderId = context.GetInput<string>();

    // Chain activities — each runs exactly once (idempotent, replayed from history)
    await context.CallActivityAsync("ValidateOrder", orderId);
    await context.CallActivityAsync("ReserveInventory", orderId);
    var paymentRef = await context.CallActivityAsync<string>("ProcessPayment", orderId);
    await context.CallActivityAsync("SendConfirmationEmail", orderId);

    return paymentRef;
}

// Activity — does the actual work (can call external services, write to DB)
[Function("ValidateOrder")]
public static async Task ValidateOrder([ActivityTrigger] string orderId, FunctionContext context)
{
    // Activities can have any I/O — orchestrators cannot
    var logger = context.GetLogger("ValidateOrder");
    logger.LogInformation("Validating order {OrderId}", orderId);
    // ... validation logic
}
```

**Pattern 2 — Fan-Out / Fan-In (parallel execution):**
```csharp
[Function("BatchProcessOrchestrator")]
public static async Task<List<string>> BatchOrchestrator(
    [OrchestrationTrigger] TaskOrchestrationContext context)
{
    var items = context.GetInput<List<string>>();

    // Fan-out — fire all activities in parallel
    var tasks = items.Select(item =>
        context.CallActivityAsync<string>("ProcessItem", item));

    // Fan-in — wait for all to complete
    var results = await Task.WhenAll(tasks);
    return results.ToList();
}
```

**Pattern 3 — Human Approval (wait for external event):**
```csharp
[Function("ApprovalOrchestrator")]
public static async Task<bool> ApprovalOrchestrator(
    [OrchestrationTrigger] TaskOrchestrationContext context)
{
    var request = context.GetInput<ApprovalRequest>();

    // Send approval email (activity)
    await context.CallActivityAsync("SendApprovalEmail", request);

    // Wait for human to approve/reject — timeout after 72 hours
    using var cts = new CancellationTokenSource();
    var timeout = context.CreateTimer(context.CurrentUtcDateTime.AddHours(72), cts.Token);

    var approvalTask = context.WaitForExternalEvent<bool>("ApprovalResponse");

    var winner = await Task.WhenAny(approvalTask, timeout);

    if (winner == approvalTask)
    {
        cts.Cancel();   // Cancel timeout
        return approvalTask.Result;
    }

    // Timeout — auto-reject
    return false;
}

// HTTP endpoint to send approval (called by the approver clicking email link)
[Function("SendApprovalResponse")]
public static async Task<HttpResponseData> SendApprovalResponse(
    [HttpTrigger(AuthorizationLevel.Function, "post")] HttpRequestData req,
    [DurableClient] DurableTaskClient client)
{
    var body = await req.ReadFromJsonAsync<ApprovalResponseBody>();
    await client.RaiseEventAsync(body.InstanceId, "ApprovalResponse", body.Approved);

    var response = req.CreateResponse(HttpStatusCode.OK);
    return response;
}
```

---

### App Settings — Key Vault References (No Plain-Text Secrets)

```json
// local.settings.json (development only — never commit)
{
  "IsEncrypted": false,
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "ServiceBusConnection__fullyQualifiedNamespace": "mysb.servicebus.windows.net"
  }
}
```

```bicep
// Production — Key Vault references in Bicep
siteConfig: {
  appSettings: [
    // Storage via managed identity (no connection string)
    { name: 'AzureWebJobsStorage__accountName', value: storageAccount.name }
    { name: 'AzureWebJobsStorage__credential', value: 'managedidentity' }

    // Service Bus via managed identity
    { name: 'ServiceBusConnection__fullyQualifiedNamespace', value: '${serviceBusNamespace.name}.servicebus.windows.net' }
    { name: 'ServiceBusConnection__credential', value: 'managedidentity' }

    // App-specific secret from Key Vault
    { name: 'MyApiKey', value: '@Microsoft.KeyVault(SecretUri=${keyVault.properties.vaultUri}secrets/MyApiKey/)' }
  ]
}
```

---

### CI/CD — Azure DevOps Pipeline

```yaml
trigger:
  branches:
    include: [main]
  paths:
    include: [src/functions/**, infra/functions/**]

variables:
  - group: functions-prod-vars
  - name: buildConfiguration
    value: Release

stages:
- stage: Build
  jobs:
  - job: BuildFunction
    pool:
      vmImage: ubuntu-latest
    steps:
    - task: UseDotNet@2
      inputs: { packageType: sdk, version: '8.x' }

    - script: dotnet publish src/functions/MyFunctionApp.csproj
        --configuration $(buildConfiguration)
        --output $(Build.ArtifactStagingDirectory)/function
      displayName: Build Function App

    - task: PublishBuildArtifacts@1
      inputs:
        pathToPublish: $(Build.ArtifactStagingDirectory)/function
        artifactName: function-drop

- stage: DeployInfra
  dependsOn: Build
  jobs:
  - deployment: DeployBicep
    environment: prod
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureResourceManagerTemplateDeployment@3
            inputs:
              deploymentScope: Resource Group
              azureResourceManagerConnection: $(serviceConnection)
              resourceGroupName: $(resourceGroupName)
              location: UK South
              csmFile: infra/functions/main.bicep
              deploymentMode: Incremental

- stage: DeployCode
  dependsOn: DeployInfra
  jobs:
  - deployment: DeployToStaging
    environment: prod
    strategy:
      runOnce:
        deploy:
          steps:
          # Deploy to staging slot first
          - task: AzureFunctionApp@2
            displayName: Deploy to Staging Slot
            inputs:
              azureSubscription: $(serviceConnection)
              appType: functionAppLinux
              appName: $(functionAppName)
              deployToSlotOrASE: true
              resourceGroupName: $(resourceGroupName)
              slotName: staging
              package: $(Pipeline.Workspace)/function-drop/**/*.zip

          # Smoke test the staging slot
          - script: |
              STAGING_URL="https://$(functionAppName)-staging.azurewebsites.net/api/health"
              STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$STAGING_URL?code=$(FUNCTION_KEY)")
              if [ "$STATUS" != "200" ]; then
                echo "Smoke test failed — status $STATUS"
                exit 1
              fi
              echo "Smoke test passed"
            displayName: Smoke Test Staging Slot

          # Swap staging → production
          - task: AzureAppServiceManage@0
            displayName: Swap Staging to Production
            inputs:
              azureSubscription: $(serviceConnection)
              Action: Swap Slots
              WebAppName: $(functionAppName)
              ResourceGroupName: $(resourceGroupName)
              SourceSlot: staging
              SwapWithProduction: true
```

---

### CI/CD — GitHub Actions

```yaml
name: Deploy Azure Function

on:
  push:
    branches: [main]
    paths: ['src/functions/**', 'infra/functions/**']

permissions:
  id-token: write
  contents: read

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    environment: prod

    steps:
    - uses: actions/checkout@v4

    - uses: actions/setup-dotnet@v4
      with: { dotnet-version: '8.x' }

    - name: Build
      run: dotnet publish src/functions/MyFunctionApp.csproj -c Release -o ./publish

    - uses: azure/login@v2
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

    - name: Deploy to Staging Slot
      uses: azure/functions-action@v1
      with:
        app-name: func-myapp-prod
        slot-name: staging
        package: ./publish

    - name: Smoke Test Staging
      run: |
        STATUS=$(curl -sf -o /dev/null -w "%{http_code}" \
          "https://func-myapp-prod-staging.azurewebsites.net/api/health")
        [ "$STATUS" = "200" ] || (echo "Smoke test failed: $STATUS" && exit 1)

    - name: Swap to Production
      run: |
        az functionapp deployment slot swap \
          --resource-group rg-myapp-prod \
          --name func-myapp-prod \
          --slot staging \
          --target-slot production
```

---

### Monitoring — Function-Specific KQL

```kql
// Failed function invocations in last 1 hour
requests
| where timestamp > ago(1h)
| where cloud_RoleName startswith "func-"
| where success == false
| summarize Failures = count() by operation_Name, resultCode
| order by Failures desc

// Function execution duration P95 by function name
requests
| where timestamp > ago(24h)
| where cloud_RoleName startswith "func-"
| summarize P95 = percentile(duration, 95), Count = count()
    by operation_Name
| order by P95 desc

// Throttled executions (429 — scaling limit hit)
requests
| where timestamp > ago(1h)
| where resultCode == "429"
| summarize ThrottleCount = count() by bin(timestamp, 5m), operation_Name

// Durable function orchestration failures
traces
| where timestamp > ago(24h)
| where message contains "Orchestration"
| where severityLevel >= 3   // Warning+
| project timestamp, message, operation_Id
| order by timestamp desc
```

---

### Best Practices

- Use **Flex Consumption** for all new serverless Functions — not the legacy Consumption plan
- Always use **.NET isolated worker model** — in-process retires November 2026
- Give each Function App its **own dedicated storage account** (especially for Durable + Event Hub)
- Never put secrets in app settings — use **Key Vault references** + managed identity
- Use **`__accountName` + managed identity** for Storage/Service Bus connections (no connection strings)
- Keep orchestrator functions **deterministic and free of I/O** — all I/O goes in activities
- Make activity functions **idempotent** — Durable Functions may replay them
- Deploy to a **staging slot** first, smoke test, then swap — zero-downtime, instant rollback
- Set `functionTimeout` in `host.json` explicitly — default is 5 min on Consumption, 30 min on Premium
- Enable **Application Insights** on every Function App (already done with OTel Distro)
- Use `always-ready instances` on Flex Consumption for HTTP-triggered functions with SLA requirements
