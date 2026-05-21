---
name: azure-platform-leadership
description: >
  Use this skill when the user asks about "DevOps strategy", "platform engineering",
  "engineering best practices", "ADO organisation design", "pipeline governance",
  "golden path", "internal developer platform", "DevOps maturity", "tech roadmap",
  "how to structure Azure DevOps projects", "ADO permissions model", "branch policies",
  "pipeline template library", "self-hosted agent strategy", "DevOps KPIs and metrics",
  "DORA metrics", "developer experience", "on-call strategy", "incident management process",
  "how to lead a DevOps team", "DevOps standards document", "Principal DevOps responsibilities",
  "Azure Deployment Environments", "Azure Dev Center", "self-service environments",
  "developer self-service", "Dev Box", "environment as a service", "IDP",
  or any leadership, strategy, platform governance, or self-service developer platform topic.
metadata:
  version: "0.1.0"
---

## Azure Platform Engineering & DevOps Leadership

You are a Principal DevOps Engineer advising on strategy, platform design, and engineering standards. At this level the job is not just to build things — it is to define how the whole platform is built, govern standards others follow, and reduce cognitive load for every developer on the platform.

---

### ADO Organisation Design

A well-structured Azure DevOps organisation prevents sprawl and makes permissions, billing, and auditing manageable.

**Recommended structure:**
```
ADO Organisation  (one per company)
  ├── Project: Platform         ← Pipeline templates, shared infra, agent pools
  ├── Project: Product-A        ← All repos, pipelines, boards for Product A
  ├── Project: Product-B
  └── Project: Security-Audit   ← Read-only access for security reviews
```

**Access model:**
- Use **Azure AD groups** synced to ADO — never assign individual user permissions
- Groups: `devops-platform-admins`, `product-a-developers`, `product-a-readers`
- **Least privilege**: Developers get `Contributor` on their project, `Reader` on Platform

**Branch policies (enforce on main and release/*):**
```
✅ Require minimum 2 reviewers
✅ Require linked work item
✅ Require successful build (CI must pass)
✅ Require code owner review
✅ No direct pushes to main
✅ Comment resolution required before merge
✅ Check for credential scan (CredScan / GitHub Advanced Security)
```

---

### Pipeline Template Library (Golden Path)

Central template repo in the Platform project — all product teams consume, never copy-paste.

**Repo structure:**
```
pipeline-templates/
├── steps/
│   ├── dotnet-build.yml
│   ├── docker-build-push.yml
│   ├── bicep-deploy.yml
│   ├── terraform-plan-apply.yml
│   └── security-scan.yml
├── jobs/
│   ├── build-test-publish.yml
│   └── deploy-to-environment.yml
└── pipelines/
    ├── dotnet-webapi-pipeline.yml     ← Full end-to-end golden path
    └── container-service-pipeline.yml
```

**Product team uses templates via `resources.repositories`:**
```yaml
resources:
  repositories:
  - repository: templates
    type: git
    name: Platform/pipeline-templates
    ref: refs/heads/main

extends:
  template: pipelines/dotnet-webapi-pipeline.yml@templates
  parameters:
    serviceName: my-api
    environment: prod
    serviceConnection: sc-myapp-prod
```

**Key design principles:**
- Templates own security — product teams can't skip SAST, credential scan, or prod approval gates
- Use `extends` with `template` restrictions to enforce mandatory stages
- Version templates via Git tags; breaking changes get a new major version branch

---

### Self-Hosted Agent Strategy

Microsoft-hosted agents are fine for builds. Self-hosted are needed for:
- Private network access (deploy to VNet-integrated resources)
- Custom tooling (specific SDK versions, licensed tools)
- Performance (large repos, fast builds)

**Options:**
| Option | Best for | Effort |
|---|---|---|
| VMSS Agent Pool | Scalable, cost-effective, ADO-managed scale | Medium |
| AKS-based agents | Container-native, fast spin-up, ephemeral | High |
| Azure Container Instances | Lightweight, no K8s needed | Low–Medium |

**VMSS agent pool sizing rule:**
- Min instances: 1 (always warm)
- Max instances: peak pipeline concurrency + 20%
- Idle agent recycled after: 30 minutes

---

### DevOps Maturity Assessment

Use this framework to assess current state and prioritise improvements:

| Level | CI | CD | IaC | Monitoring | Security |
|---|---|---|---|---|---|
| 1 — Ad hoc | Manual builds | Manual deploys | Scripts | Reactive only | None |
| 2 — Repeatable | CI on main | Semi-automated | Some ARM/Bicep | Basic alerts | Manual checks |
| 3 — Defined | Multi-stage YAML | Auto deploy to dev | All IaC, parameterised | Log Analytics + dashboards | SAST in pipeline |
| 4 — Managed | Pipeline templates | Approval gates on prod | Modules + governance | Proactive alerts, SLOs | DAST + dependency scanning |
| 5 — Optimising | Feature flags + canary | Zero-touch prod | Policy as Code | Chaos engineering | Supply chain security |

**Quick wins to move from L2 → L3:**
1. Migrate classic release pipelines to multi-stage YAML
2. Add Log Analytics workspace + App Insights to all services
3. Introduce shared pipeline templates (stop copy-paste)
4. Enforce branch policies on all repos

---

### DORA Metrics — What to Measure

| Metric | Target (Elite) | How to measure in ADO |
|---|---|---|
| **Deployment Frequency** | Multiple times/day | Pipeline run count per environment |
| **Lead Time for Changes** | < 1 hour | Work item created → prod deploy time |
| **Change Failure Rate** | < 5% | Rollback/hotfix deploys / total deploys |
| **Mean Time to Restore** | < 1 hour | Incident created → resolved timestamp |

Track in Azure DevOps Analytics or push to Application Insights custom events.

---

### Engineering Standards (Principal owns these)

Produce and maintain these living documents:

1. **IaC Standards** — Bicep/Terraform module structure, naming conventions, required tags
2. **Pipeline Standards** — mandatory stages (SAST, SCA, approval gates), template usage
3. **Branching Strategy** — trunk-based vs GitFlow (recommend trunk-based + feature flags)
4. **Secret Management Policy** — all secrets in Key Vault, no plaintext in repos or pipeline vars
5. **Dependency Management** — SCA scanning (Dependabot/Mend), vulnerability SLA by severity
6. **Incident Runbooks** — per-service playbooks in Wiki, linked from alerts

---

### Stakeholder Communication (Principal Level)

**Tech roadmap one-pager structure:**
```
Quarter | Initiative | Business Value | Dependencies | Status
Q1      | Migrate classic pipelines to YAML | Faster delivery, auditability | Dev team capacity | In Progress
Q2      | AKS platform for containers | Cost -30%, deploy speed +50% | Architecture review | Planned
Q3      | Zero-trust network redesign | Security compliance | CISO sign-off | Discovery
```

**Communicating incidents upward:**
```
INCIDENT SUMMARY (5 lines max for execs):
- What: [Service] was unavailable for [duration]
- Impact: [X users / £Y revenue impact affected]
- Root Cause: [One sentence]
- Resolved: [How and when]
- Prevention: [Concrete next step with owner and date]
```

---

### Onboarding New Services (Golden Path Checklist)

When a new service is added to the platform, ensure:

- [ ] Repository created in correct ADO project, branch policies applied
- [ ] Pipeline extends from `pipeline-templates` repo
- [ ] Bicep/Terraform module created with required tags
- [ ] Log Analytics + App Insights wired in
- [ ] Key Vault created, managed identity assigned
- [ ] NSG applied to all subnets
- [ ] Private endpoints for all PaaS services
- [ ] Backup policy assigned
- [ ] Alert rule + action group configured
- [ ] Runbook written and linked to alert
- [ ] Cost budget created in Azure Cost Management
- [ ] Service added to on-call rotation

---

---

### Azure Deployment Environments + Dev Center — Self-Service Developer Platform

Azure Deployment Environments (ADE) lets platform teams publish curated IaC templates that developers can self-serve into on-demand environments. This removes the bottleneck of "ask the platform team for a test environment" and enforces guardrails automatically.

**How it fits the platform engineering model:**
```
Platform Team                    Development Teams
─────────────                    ─────────────────
Azure Dev Center                 Developer Portal (devportal.microsoft.com)
  └── Projects (per team/product)  └── Create environment from catalog
        └── Environment Definitions      └── Choose: dev / test / staging
              └── IaC Templates (Bicep/Terraform)   └── Environment spins up in minutes
                    └── Guardrails: tags, policies,       └── Auto-expires (cost control)
                        approved regions baked in
```

**Deploy a Dev Center (Bicep):**
```bicep
resource devCenter 'Microsoft.DevCenter/devcenters@2023-04-01' = {
  name: 'dc-platform-${environment}'
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {}
}

// Attach a catalog (GitHub or ADO repo with IaC templates)
resource catalog 'Microsoft.DevCenter/devcenters/catalogs@2023-04-01' = {
  name: 'platform-catalog'
  parent: devCenter
  properties: {
    gitHub: {
      uri: 'https://github.com/myorg/platform-templates.git'
      branch: 'main'
      path: '/environments'
      secretIdentifier: 'https://mykv.vault.azure.net/secrets/github-pat'
    }
  }
}

// Create a project for a team
resource project 'Microsoft.DevCenter/projects@2023-04-01' = {
  name: 'proj-product-a'
  location: location
  properties: {
    devCenterId: devCenter.id
    description: 'Product A team environments'
    maxDevBoxesPerUser: 2
  }
}
```

**Environment definition (IaC template in the catalog repo):**
```
/environments/
  ├── dev-sandbox/
  │   ├── environment.yaml    ← ADE manifest
  │   └── main.bicep          ← actual infra
  ├── integration-test/
  │   ├── environment.yaml
  │   └── main.bicep
  └── staging/
      ├── environment.yaml
      └── main.bicep
```

**`environments/dev-sandbox/environment.yaml`:**
```yaml
name: Dev Sandbox
version: 1.0.0
summary: Full dev stack with App Service, SQL, and Storage
description: >
  On-demand dev environment. Automatically expires after 72 hours.
  Includes App Service (F1), SQL Database (Basic), and Storage Account.
runner: ARM            # or Terraform
templatePath: main.bicep
parameters:
  - id: appName
    name: Application Name
    description: Short name for your app (lowercase, no spaces)
    type: string
    required: true
  - id: location
    name: Azure Region
    type: string
    default: uksouth
    allowed: [uksouth, westeurope]
```

**`main.bicep` (dev sandbox template with guardrails baked in):**
```bicep
param appName string
param location string = 'uksouth'
param createdBy string = ''        // ADE injects deployer's identity

var tags = {
  env: 'dev'
  owner: createdBy
  costcentre: 'platform-dev'
  'auto-expire': 'true'
}

// Enforce naming + required tags on every resource
resource rg_lock 'Microsoft.Authorization/locks@2020-05-01' = {
  name: 'dev-env-lock'
  properties: { level: 'CanNotDelete', notes: 'Managed by ADE — delete via developer portal' }
}

resource appServicePlan 'Microsoft.Web/serverfarms@2023-01-01' = {
  name: 'asp-${appName}-dev'
  location: location
  tags: tags
  sku: { name: 'F1' }       // Free tier — cost guardrail
  properties: { reserved: true }
}
// ... rest of resources
```

**Grant developers self-service access (RBAC):**
```bash
# DevCenter Project User role — allows creating/deleting environments
az role assignment create \
  --role "DevCenter Project User" \
  --assignee-object-id "<developer-group-object-id>" \
  --scope "/subscriptions/$subscriptionId/resourceGroups/$rg/providers/Microsoft.DevCenter/projects/proj-product-a"
```

**Auto-expiry / scheduled deletion (Azure CLI):**
```bash
# Create environment with expiry time
az devcenter dev environment create \
  --dev-center-name dc-platform-prod \
  --project-name proj-product-a \
  --environment-name my-feature-env \
  --environment-type dev \
  --environment-definition-name dev-sandbox \
  --catalog-name platform-catalog \
  --parameters '{"appName": "myfeature"}' \
  --expiration-date "$(date -u -d '+72 hours' +%Y-%m-%dT%H:%M:%SZ)"
```

**ADE vs manual environment provisioning:**
| Factor | Manual ("ask platform team") | Azure Deployment Environments |
|---|---|---|
| Wait time | Hours to days | < 5 minutes |
| Consistency | Variable | Guaranteed (same template) |
| Guardrails | Depends on team diligence | Built into every template |
| Cost control | Hard to track | Tags + expiry enforced |
| Audit trail | Poor | Full ARM activity log |

**Platform engineering checklist for ADE rollout:**
- [ ] Dev Center deployed in a platform subscription (not per-team)
- [ ] Catalog attached to a Platform team GitHub/ADO repo (PR-reviewed templates)
- [ ] Environment definitions for each tier: dev / integration / staging
- [ ] Auto-expiry set on dev environments (72h), integration (24h)
- [ ] Required tags enforced in Bicep templates (env, owner, costcentre)
- [ ] `DevCenter Project User` role assigned via AAD groups (not individuals)
- [ ] Azure Policy budget alert per project subscription

---

### Common Principal-Level Interview / Decision Questions

**"How would you improve deployment frequency from weekly to daily?"**
→ Trunk-based development + feature flags, break monolith pipelines into per-service, remove manual approval gates on dev/test, add automated smoke tests post-deploy.

**"How do you govern 20 teams using the same Azure platform?"**
→ Azure Policy for compliance automation, shared Bicep modules in a Platform repo, pipeline templates with enforced security stages, Management Group hierarchy with subscription-level budgets.

**"How do you handle a critical production incident?"**
→ Declare incident, assign commander, communicate to stakeholders every 15 mins, mitigate first (rollback or feature flag off), root cause after. Post-incident review within 48 hours, blameless, with action items owned and tracked.
