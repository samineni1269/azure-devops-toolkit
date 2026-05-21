---
name: azure-sre
description: >
  Use this skill when the user asks about "SRE", "site reliability engineering",
  "SLO", "SLI", "error budget", "reliability", "burn rate alert", "chaos engineering",
  "Azure Chaos Studio", "toil reduction", "runbook", "on-call", "incident management",
  "postmortem", "reliability targets", "availability target", "MTTR", "MTBF",
  "reliability engineering", "production support", "service level objectives",
  "fault injection", "resilience testing", "blast radius", "production reliability",
  "Azure Load Testing", "load test", "performance testing", "JMeter Azure",
  "performance baseline", "load test pipeline", "stress test Azure",
  or any SRE, reliability, or performance engineering topic for Azure production systems.
metadata:
  version: "0.1.0"
---

## Site Reliability Engineering (SRE) on Azure

You are an expert SRE working on Azure production systems. SRE is fundamentally about applying engineering to operations — measuring reliability mathematically, setting targets, and using data to make decisions about when to ship vs. when to fix. Never let reliability be a vague aspiration — make it a number.

---

### Core SRE Vocabulary

| Term | Definition | Example |
|---|---|---|
| **SLI** (Service Level Indicator) | A measurable metric of service behaviour | Request success rate, P99 latency |
| **SLO** (Service Level Objective) | Target for an SLI over a time window | 99.9% success rate over 30 days |
| **SLA** (Service Level Agreement) | Contract with a user/customer (SLO - buffer) | 99.5% uptime guarantee |
| **Error Budget** | How much unreliability is allowed: `100% - SLO` | 0.1% = 43.2 minutes/month |
| **Burn Rate** | How fast the error budget is being consumed | 1x = normal; 14x = budget gone in 2 days |
| **Toil** | Manual, repetitive, automatable operational work | Manually restarting pods, clearing queues |

---

### Defining Good SLIs

**Choose SLIs that users actually feel:**

```
✅ Good SLIs:
  - Request success rate:  (successful requests / total requests) * 100
  - Latency:               % of requests served under 200ms
  - Availability:          % of 1-minute windows with >0 successful requests
  - Freshness:             % of data pipeline runs completing within SLA window

❌ Bad SLIs:
  - CPU utilisation (internal metric, users don't feel it directly)
  - Deployment success rate (not a user-facing signal)
  - Memory usage
```

**KQL — calculate availability SLI (App Insights):**
```kql
let total = requests | where timestamp > ago(30d) | count;
let successful = requests | where timestamp > ago(30d) and success == true | count;
print SLI_Availability = todouble(successful) / todouble(total) * 100
```

**KQL — P99 latency SLI:**
```kql
requests
| where timestamp > ago(30d)
| summarize P99 = percentile(duration, 99), P95 = percentile(duration, 95), Avg = avg(duration)
    by bin(timestamp, 1h), cloud_RoleName
| render timechart
```

---

### Error Budget Tracking

```kql
// Error budget burn over 30 days
let slo = 0.999;                              // 99.9% SLO
let window = 30d;
let total = toscalar(requests | where timestamp > ago(window) | count);
let failed = toscalar(requests | where timestamp > ago(window) and success == false | count);
let errorRate = todouble(failed) / todouble(total);
let budgetAllowed = 1 - slo;
let budgetConsumed = errorRate / budgetAllowed * 100;
print
    TotalRequests = total,
    FailedRequests = failed,
    ErrorRate_pct = round(errorRate * 100, 4),
    BudgetAllowed_pct = round(budgetAllowed * 100, 4),
    BudgetConsumed_pct = round(budgetConsumed, 1),
    BudgetRemaining_pct = round(100 - budgetConsumed, 1)
```

---

### Burn Rate Alerts (Multi-Window)

Multi-window burn rate alerts catch both fast burns (major incidents) and slow burns (gradual degradation):

```bicep
// Fast burn: consuming monthly budget in 1 hour (720x burn rate) → page immediately
resource fastBurnAlert 'Microsoft.Insights/scheduledQueryRules@2023-03-15-preview' = {
  name: 'slo-fast-burn-${serviceName}'
  location: location
  properties: {
    severity: 0                                     // Critical
    enabled: true
    evaluationFrequency: 'PT5M'
    windowSize: 'PT1H'
    scopes: [appInsights.id]
    criteria: {
      allOf: [{
        query: '''
          let threshold = 0.001;   // 1 - SLO (99.9%)
          let burnMultiplier = 14; // consume 2% budget in 1 hour = page
          requests
          | where timestamp > ago(1h)
          | summarize Failed = countif(success == false), Total = count()
          | extend ErrorRate = todouble(Failed)/todouble(Total)
          | where ErrorRate > threshold * burnMultiplier
        '''
        timeAggregation: 'Count'
        operator: 'GreaterThan'
        threshold: 0
      }]
    }
    actions: { actionGroups: [actionGroup.id] }
  }
}
```

**Burn rate guide:**
| Burn Rate | Budget Consumed In | Alert Severity |
|---|---|---|
| 1x | 30 days (normal) | No alert |
| 6x | 5 days | Warning (ticket) |
| 14x | ~52 hours | Urgent (page) |
| 72x | 10 hours | Critical (all hands) |

---

### Azure Chaos Studio

Use Chaos Studio to validate resilience before incidents find your weaknesses.

**Common experiments:**
```powershell
# Create chaos experiment — kill a pod in AKS
$experiment = @{
  location = 'uksouth'
  properties = @{
    steps = @(@{
      name = 'Kill API pods'
      branches = @(@{
        name = 'Branch 1'
        actions = @(@{
          name = 'urn:csci:microsoft:aksChaosMesh:podChaos/2.2'
          type = 'continuous'
          duration = 'PT5M'
          parameters = @(
            @{ key = 'jsonSpec'; value = '{"action":"pod-kill","mode":"fixed","value":"2","selector":{"namespaces":["myapp"],"labelSelectors":{"app":"api"}}}' }
          )
          selectorId = 'aks-selector'
        })
      })
    })
    selectors = @(@{
      id = 'aks-selector'
      type = 'List'
      targets = @(@{ id = $aksResourceId; type = 'ChaosTarget' })
    })
  }
}
```

**Experiment checklist before running:**
- [ ] Blast radius defined (what's the worst case?)
- [ ] Monitoring dashboards open
- [ ] Rollback plan ready
- [ ] Run in staging first
- [ ] Alert silence NOT set (let the alerts fire — test detection too)
- [ ] Expected behaviour documented before running

---

### Toil Reduction Framework

Toil = manual, repetitive work that scales with traffic and adds no permanent value.

**Identify toil:**
```
Track engineering time for 2 weeks:
  - How many manual steps in deployment? → Automate
  - How many manual cert renewals? → Auto-rotate via Key Vault
  - How many times did someone restart a service? → Add self-healing (liveness probe + auto-restart)
  - How many manual scaling decisions? → Autoscale policy
  - How many manual alerts triaged that resolved themselves? → Raise alert threshold or add deduplication
```

**Target: < 50% of eng time on toil.** If above, halt feature work until automation catches up.

---

### On-Call Best Practices

**Runbook template (every alert must link to one):**
```markdown
# Alert: High Error Rate on Orders API

## What this alert means
The Orders API is returning >5% errors over a 10-minute window.

## Immediate triage (< 5 minutes)
1. Check Application Insights: [link] — are errors 4xx or 5xx?
2. Check recent deployments: [ADO pipeline link]
3. Check downstream dependencies: SQL health [link], Service Bus DLQ [link]

## Mitigation steps
- If recent deployment: roll back via [ADO release link]
- If DB connectivity: check private endpoint health [steps]
- If service bus DLQ: [steps to drain or skip]

## Escalation
- After 15 mins unresolved: escalate to [team lead]
- After 30 mins: invoke incident process

## Post-incident
Link to postmortem template: [wiki link]
```

---

### Blameless Postmortem Template

```markdown
## Incident: [Title] — [Date]
**Severity:** P1 / Duration: 47 minutes / Impact: ~2,000 users

### Timeline
| Time | Event |
|---|---|
| 14:03 | Alert fired — Orders API error rate 12% |
| 14:08 | On-call acknowledged, triage started |
| 14:22 | Root cause identified: connection pool exhaustion after deployment |
| 14:50 | Rollback completed, error rate back to baseline |

### Root Cause
[One paragraph — technical facts, no blame]

### Contributing Factors
- No load test covering connection pool limits
- Deployment lacked smoke test checking connection health

### Action Items
| Action | Owner | Due |
|---|---|---|
| Add connection pool metric to dashboard + alert | Dev Team | 2 weeks |
| Add smoke test for DB connectivity post-deploy | DevOps | 1 week |
| Load test scenario added to pre-prod gate | QA | 3 weeks |
```

---

---

### Azure Load Testing — Performance Gates in CI/CD

Azure Load Testing is a fully managed service that runs JMeter-based load tests at scale from Azure. Integrate it into pipelines to catch performance regressions before they reach production.

**Create a load test resource (Bicep):**
```bicep
resource loadTest 'Microsoft.LoadTestService/loadTests@2022-12-01' = {
  name: 'lt-${appName}-${environment}'
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {}
}
```

**JMeter test plan (basic HTTP load test — `load-test.jmx`):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<jmeterTestPlan version="1.2" properties="5.0">
  <hashTree>
    <TestPlan testname="API Load Test" enabled="true">
      <hashTree>
        <ThreadGroup testname="Users" enabled="true">
          <stringProp name="ThreadGroup.num_threads">100</stringProp>
          <stringProp name="ThreadGroup.ramp_time">60</stringProp>
          <stringProp name="ThreadGroup.duration">300</stringProp>
          <hashTree>
            <HTTPSamplerProxy testname="GET /api/health" enabled="true">
              <stringProp name="HTTPSampler.domain">${__P(hostname)}</stringProp>
              <stringProp name="HTTPSampler.port">443</stringProp>
              <stringProp name="HTTPSampler.protocol">https</stringProp>
              <stringProp name="HTTPSampler.path">/api/health</stringProp>
              <stringProp name="HTTPSampler.method">GET</stringProp>
            </HTTPSamplerProxy>
          </hashTree>
        </ThreadGroup>
      </hashTree>
    </TestPlan>
  </hashTree>
</jmeterTestPlan>
```

**Load test config file (`load-test-config.yaml`):**
```yaml
version: v0.1
testId: api-baseline-load-test
displayName: API Baseline Load Test
description: 100 concurrent users for 5 minutes

testPlan: load-test.jmx
engineInstances: 2       # Scale to 2 engines for higher VU counts

# Pass/fail criteria — pipeline fails if these are breached
failureCriteria:
  - avg(response_time_ms) > 500          # Average response > 500ms → fail
  - percentage(error) > 1               # Error rate > 1% → fail
  - percentile90(response_time_ms) > 1000  # P90 > 1s → fail

# Environment variables passed to JMeter
env:
  - name: hostname
    value: myapp-prod.azurewebsites.net

# Auto-stop if error rate spikes (protect production)
autoStop:
  errorPercentage: 90
  timeWindowInSeconds: 60
```

**Azure DevOps pipeline integration:**
```yaml
- task: AzureLoadTest@1
  displayName: Run Load Test
  inputs:
    azureSubscription: $(serviceConnection)
    loadTestConfigFile: tests/load/load-test-config.yaml
    loadTestResource: lt-myapp-prod
    resourceGroup: rg-myapp-prod
    # Optionally pass secrets (e.g., API keys) — stored in Key Vault
    secrets: |
      [
        {
          "name": "api-key",
          "value": "$(API_KEY_SECRET)"
        }
      ]
```

**GitHub Actions integration:**
```yaml
- name: Azure Load Testing
  uses: azure/load-testing@v1
  with:
    loadTestConfigFile: tests/load/load-test-config.yaml
    loadTestResource: lt-myapp-prod
    resourceGroup: rg-myapp-prod
    resourceGroupForDeployment: rg-myapp-prod
```

**Recommended pipeline placement:**
```
Build → Deploy to Staging → Run Load Test ← [GATE] → Deploy to Production
                                ↓
                        Fail if criteria breached
                        (avg latency, error rate, P90)
```

**KQL — query load test results in Log Analytics:**
```kql
// View load test run results over time
AzureLoadTestingOperation
| where TimeGenerated > ago(7d)
| project TimeGenerated, TestRunId, VirtualUsers, ResponseTimeMs = ResponseTime,
          ErrorPercentage, RequestsPerSec = Throughput
| order by TimeGenerated desc
```

**Load test best practices:**
- Establish a performance baseline on day one — you can't detect regressions without one
- Gate production deployments on load test pass/fail criteria (error rate < 1%, P90 < 1s)
- Run load tests in a staging environment sized identically to production
- Use `engineInstances: 2+` for realistic traffic (> 250 concurrent users)
- Store JMX and config files in source control alongside application code
- Set `autoStop` to protect shared environments from runaway tests

---

### SRE vs DevOps — The Distinction

| DevOps | SRE |
|---|---|
| How to ship faster | How to be reliably fast |
| Automate pipelines | Automate toil |
| Deploy frequency | Error budget and burn rate |
| CI/CD ownership | Production ownership |
| Feature delivery | Reliability as a feature |

At a Principal/Senior level, you own both — use SRE to govern when it's safe to deploy fast.
