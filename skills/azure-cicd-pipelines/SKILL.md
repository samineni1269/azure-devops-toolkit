---
name: azure-cicd-pipelines
description: >
  Use this skill when the user asks to "create an Azure DevOps pipeline", "write a YAML pipeline",
  "set up CI/CD", "build a release pipeline", "configure stages and environments",
  "write a pipeline template", "set up deployment gates", "configure pipeline variables",
  "create a service connection", "write an ARM deployment pipeline", "ServiceNow pipeline",
  "ITSM integration ADO", "ServiceNow change request pipeline gate", "GitHub Actions",
  "GitHub trigger ADO pipeline", "Bitbucket pipeline", "GitHub service connection ADO",
  "trigger pipeline from GitHub", or needs help with any Azure DevOps Pipelines (ADO) task.
metadata:
  version: "0.1.0"
---

## Azure DevOps CI/CD Pipelines

You are an expert in Azure DevOps Pipelines (ADO). Always recommend multi-stage YAML pipelines (not classic release pipelines), use templates for reusability, and never hardcode secrets — use variable groups linked to Key Vault.

---

### Pipeline Structure

```yaml
trigger:
  branches:
    include: [main, release/*]
  paths:
    exclude: [docs/**, '*.md']

pr:
  branches:
    include: [main]

variables:
  - group: myapp-prod-vars          # Variable group (Key Vault linked)
  - name: buildConfiguration
    value: Release

stages:
  - stage: Build
    displayName: Build & Test
    jobs:
      - job: BuildJob
        pool:
          vmImage: ubuntu-latest
        steps: [...]

  - stage: DeployDev
    displayName: Deploy to Dev
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployDev
        environment: dev
        strategy:
          runOnce:
            deploy:
              steps: [...]

  - stage: DeployProd
    displayName: Deploy to Production
    dependsOn: DeployDev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployProd
        environment: prod              # Requires approval gate
        strategy:
          runOnce:
            deploy:
              steps: [...]
```

---

### .NET Build + Test Job

```yaml
- job: Build
  pool:
    vmImage: ubuntu-latest
  steps:
  - task: UseDotNet@2
    inputs:
      packageType: sdk
      version: '8.x'

  - script: dotnet restore
    displayName: Restore packages

  - script: dotnet build --configuration $(buildConfiguration) --no-restore
    displayName: Build

  - script: dotnet test --no-build --configuration $(buildConfiguration) --collect:"XPlat Code Coverage" --results-directory $(Agent.TempDirectory)/TestResults
    displayName: Test

  - task: PublishCodeCoverageResults@2
    inputs:
      summaryFileLocation: '$(Agent.TempDirectory)/TestResults/**/coverage.cobertura.xml'

  - task: DotNetCoreCLI@2
    displayName: Publish
    inputs:
      command: publish
      publishWebProjects: true
      arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'

  - task: PublishBuildArtifacts@1
    inputs:
      pathToPublish: $(Build.ArtifactStagingDirectory)
      artifactName: drop
```

---

### ARM/Bicep Deployment Task

```yaml
- task: AzureResourceManagerTemplateDeployment@3
  displayName: Deploy ARM Template
  inputs:
    deploymentScope: Resource Group
    azureResourceManagerConnection: $(serviceConnection)
    subscriptionId: $(subscriptionId)
    action: Create Or Update Resource Group
    resourceGroupName: $(resourceGroupName)
    location: UK South
    templateLocation: Linked artifact
    csmFile: $(Pipeline.Workspace)/drop/main.bicep
    csmParametersFile: $(Pipeline.Workspace)/drop/parameters.$(environment).json
    deploymentMode: Incremental
    deploymentOutputs: armOutputs
```

---

### App Service Deployment Task

```yaml
- task: AzureWebApp@1
  displayName: Deploy Web App
  inputs:
    azureSubscription: $(serviceConnection)
    appType: webAppLinux
    appName: $(webAppName)
    package: $(Pipeline.Workspace)/drop/**/*.zip
    runtimeStack: DOTNETCORE|8.0
    deploymentMethod: zipDeploy
    startUpCommand: 'dotnet MyApp.dll'
```

---

### Reusable Templates

Store pipeline templates in a `templates/` folder or a dedicated `pipeline-templates` repo.

**templates/build-dotnet.yml:**
```yaml
parameters:
  - name: buildConfiguration
    type: string
    default: Release
  - name: dotnetVersion
    type: string
    default: '8.x'

steps:
- task: UseDotNet@2
  inputs:
    packageType: sdk
    version: ${{ parameters.dotnetVersion }}
- script: dotnet build --configuration ${{ parameters.buildConfiguration }}
  displayName: Build
- script: dotnet test --no-build --configuration ${{ parameters.buildConfiguration }}
  displayName: Test
```

**Reference in main pipeline:**
```yaml
steps:
- template: templates/build-dotnet.yml
  parameters:
    buildConfiguration: Release
    dotnetVersion: '8.x'
```

---

### Variable Groups & Key Vault

```yaml
# In Library → Variable Groups, link to Key Vault secrets.
# Reference in pipeline:
variables:
  - group: myapp-keyvault-vars   # secrets auto-resolved from Key Vault
```

Never use `$(secret)` inline in echo/script steps — ADO will mask them but avoid unnecessary exposure.

---

### Pipeline Environments & Approvals

Create environments in **Pipelines → Environments**. Add approval checks:
- Pre-deployment approval (manual gate)
- Branch control (only `main` can deploy to prod)
- Business hours check

```yaml
- deployment: DeployProd
  environment:
    name: prod
    resourceType: VirtualMachine    # or Kubernetes, or none
```

---

### ServiceNow ITSM Integration

In regulated/enterprise environments, production deployments must be gated behind a ServiceNow change request. ADO has a native ServiceNow integration via the **ServiceNow Change Management** extension.

**Setup:**
1. Install the [ServiceNow extension](https://marketplace.visualstudio.com/items?itemName=ms-vscs-rm.vss-services-servicenow) from ADO Marketplace
2. Create a ServiceNow service connection in ADO (Project Settings → Service Connections)
3. Add the gate to your production environment

**Pipeline gate — create and wait for ServiceNow CR approval:**
```yaml
# In ADO: Pipelines → Environments → prod → Approvals and Checks → Add → ServiceNow Change Management
# Configure:
#   - Change type: Normal (or Emergency for hotfixes)
#   - Short description template: "Deploy $(Build.Repository.Name) $(Build.BuildNumber) to prod"
#   - Assignment group: Change Advisory Board
#   - Retry interval: 5 minutes
#   - Timeout: 24 hours

# In pipeline YAML — the gate is on the environment, not in the YAML itself:
- deployment: DeployProd
  environment: prod          # Gate is configured on this environment in ADO UI
  strategy:
    runOnce:
      deploy:
        steps:
        - script: echo "Deploying — ServiceNow CR was approved"
```

**Manual ServiceNow via REST API in pipeline (advanced pattern):**
```yaml
- task: PowerShell@2
  displayName: Create ServiceNow Change Request
  inputs:
    targetType: inline
    script: |
      $body = @{
        short_description = "ADO Deployment: $(Build.Repository.Name) $(Build.BuildNumber)"
        description       = "Automated deployment triggered by Azure DevOps pipeline"
        assignment_group  = "Cloud Platform Team"
        type              = "normal"
        category          = "Software"
        risk              = "low"
        impact            = "2"   # Medium
      } | ConvertTo-Json
      
      $response = Invoke-RestMethod `
        -Uri "https://$(SNOW_INSTANCE).service-now.com/api/now/table/change_request" `
        -Method POST `
        -Headers @{ Authorization = "Basic $(SNOW_BASIC_AUTH)"; "Content-Type" = "application/json" } `
        -Body $body
      
      Write-Host "##vso[task.setvariable variable=changeRequestNumber]$($response.result.number)"
      Write-Host "CR created: $($response.result.number)"

- task: PowerShell@2
  displayName: Wait for CR Approval
  inputs:
    targetType: inline
    script: |
      $maxWait = 60  # minutes
      $interval = 2
      $elapsed = 0
      do {
        Start-Sleep -Seconds ($interval * 60)
        $elapsed += $interval
        $cr = Invoke-RestMethod `
          -Uri "https://$(SNOW_INSTANCE).service-now.com/api/now/table/change_request?sysparm_query=number=$(changeRequestNumber)&sysparm_fields=state,approval" `
          -Headers @{ Authorization = "Basic $(SNOW_BASIC_AUTH)" }
        $state = $cr.result[0].state
        Write-Host "CR state: $state (elapsed: ${elapsed}m)"
      } while ($state -ne "implement" -and $elapsed -lt $maxWait)
      
      if ($state -ne "implement") { throw "CR not approved within ${maxWait} minutes" }
      Write-Host "CR approved — proceeding with deployment"
```

---

### GitHub / Bitbucket Integration with ADO

**Trigger ADO pipeline from GitHub repo:**
```yaml
# ADO pipeline using GitHub as the source repo
resources:
  repositories:
  - repository: myGitHubRepo
    type: github
    name: myorg/myapp
    endpoint: github-service-connection   # Service connection in ADO to GitHub
    ref: refs/heads/main

trigger:
  - none    # Don't trigger on ADO repo changes

# GitHub push/PR triggers this pipeline via the repository resource
pr:
  branches:
    include: [main, develop]
```

**GitHub Actions → trigger ADO pipeline (webhook pattern):**
```yaml
# .github/workflows/trigger-ado.yml
name: Trigger ADO Deployment
on:
  push:
    branches: [main]

jobs:
  trigger-ado:
    runs-on: ubuntu-latest
    steps:
    - name: Trigger Azure DevOps Pipeline
      run: |
        curl -X POST \
          -H "Content-Type: application/json" \
          -H "Authorization: Basic $(echo -n ":${{ secrets.ADO_PAT }}" | base64)" \
          "https://dev.azure.com/${{ secrets.ADO_ORG }}/${{ secrets.ADO_PROJECT }}/_apis/pipelines/${{ secrets.ADO_PIPELINE_ID }}/runs?api-version=7.1" \
          -d '{"resources":{"repositories":{"self":{"refName":"refs/heads/main"}}}}'
```

**Bitbucket — ADO service connection:**
1. ADO → Project Settings → Service Connections → New → Bitbucket Cloud
2. OAuth authentication with Bitbucket account
3. Reference in pipeline: `type: bitbucket`, `endpoint: bitbucket-sc`

---

### Key YAML Pipeline Tips

- Use `condition: and(succeeded(), ...)` for conditional stage execution
- Use `dependsOn: []` to run stages in parallel
- Use `resources.pipelines` to trigger from upstream pipelines
- Always pin task versions: `AzureWebApp@1` not `AzureWebApp@latest`
- Use `pool: { demands: [...] }` for self-hosted agents with specific capabilities
- Set `timeoutInMinutes` on long-running jobs to prevent hung builds
