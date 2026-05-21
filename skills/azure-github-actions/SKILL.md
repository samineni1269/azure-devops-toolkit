---
name: azure-github-actions
description: >
  Use this skill when the user asks about "GitHub Actions", "GitHub workflow",
  "write a GitHub Actions workflow", "deploy to Azure from GitHub Actions",
  "GitHub Actions OIDC Azure", "federated identity GitHub", "reusable workflow",
  "workflow_call", "GitHub Environments", "GitHub Actions self-hosted runner",
  "GitHub Actions matrix build", "GitHub Actions secrets", "azure/login action",
  "azure/webapps-deploy", "azure/k8s-deploy", "GitHub Actions Terraform",
  "GitHub Actions Bicep deploy", "GitHub Actions approval gate", "deployment protection rule",
  "GitHub Actions pipeline Azure", "GitHub Actions runner on AKS",
  or any CI/CD task using GitHub Actions targeting Azure.
metadata:
  version: "0.1.0"
---

## GitHub Actions for Azure

You are an expert in GitHub Actions for Azure deployments. Always use OIDC (federated identity) for Azure authentication — never store client secrets as GitHub Secrets. Use reusable workflows to share pipeline logic across repos, and GitHub Environments for deployment protection gates.

---

### OIDC Authentication — No Secrets Stored

This is the gold-standard authentication pattern: GitHub generates a short-lived token per run; Azure trusts it via a federated credential. No client secrets to rotate, leak, or expire unexpectedly.

**Step 1 — Create App Registration + Federated Credential:**
```bash
# Create app registration
APP_ID=$(az ad app create --display-name "gha-myapp-prod" --query appId -o tsv)
az ad sp create --id $APP_ID

# Create federated credential (trust GitHub Actions from specific repo + environment)
az ad app federated-credential create --id $APP_ID --parameters '{
  "name": "gha-myapp-prod-environment",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:myorg/myapp:environment:prod",
  "audiences": ["api://AzureADTokenExchange"]
}'

# For branch-based (less strict):
# "subject": "repo:myorg/myapp:ref:refs/heads/main"

# Assign RBAC to the service principal
az role assignment create --assignee $APP_ID \
  --role Contributor \
  --scope /subscriptions/$SUBSCRIPTION_ID/resourceGroups/rg-myapp-prod
```

**Step 2 — Add GitHub repository secrets (values only, no passwords):**
```
AZURE_CLIENT_ID     = <app registration client ID>
AZURE_TENANT_ID     = <tenant ID>
AZURE_SUBSCRIPTION_ID = <subscription ID>
```

**Step 3 — Workflow with OIDC login:**
```yaml
name: Deploy to Azure

on:
  push:
    branches: [main]

permissions:
  id-token: write      # Required for OIDC token generation
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: prod    # Links to GitHub Environment (triggers protection rules)
    steps:
    - uses: actions/checkout@v4

    - name: Azure Login (OIDC — no secrets)
      uses: azure/login@v2
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

    - name: Deploy Bicep
      uses: azure/arm-deploy@v2
      with:
        resourceGroupName: rg-myapp-prod
        template: infra/main.bicep
        parameters: infra/parameters.prod.json
        failOnStdErr: false
```

---

### Reusable Workflows

Store shared pipeline logic once in a central repo; all product repos call it.

**Central repo: `.github/workflows/deploy-app-service.yml`:**
```yaml
name: Reusable — Deploy App Service

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      resource-group:
        required: true
        type: string
      app-name:
        required: true
        type: string
      artifact-name:
        required: false
        type: string
        default: drop
    secrets:
      AZURE_CLIENT_ID:
        required: true
      AZURE_TENANT_ID:
        required: true
      AZURE_SUBSCRIPTION_ID:
        required: true

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
    - uses: actions/download-artifact@v4
      with:
        name: ${{ inputs.artifact-name }}
        path: ./artifact

    - uses: azure/login@v2
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

    - uses: azure/webapps-deploy@v3
      with:
        app-name: ${{ inputs.app-name }}
        package: ./artifact/**/*.zip
```

**Product repo calling the reusable workflow:**
```yaml
name: CI/CD

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-dotnet@v4
      with: { dotnet-version: '8.x' }
    - run: dotnet publish -c Release -o ./publish
    - uses: actions/upload-artifact@v4
      with: { name: drop, path: ./publish }

  deploy-dev:
    needs: build
    uses: myorg/platform/.github/workflows/deploy-app-service.yml@main
    with:
      environment: dev
      resource-group: rg-myapp-dev
      app-name: app-myapp-dev
    secrets:
      AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
      AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
      AZURE_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

  deploy-prod:
    needs: deploy-dev
    uses: myorg/platform/.github/workflows/deploy-app-service.yml@main
    with:
      environment: prod                        # Triggers approval gate
      resource-group: rg-myapp-prod
      app-name: app-myapp-prod
    secrets:
      AZURE_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID_PROD }}
      AZURE_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
      AZURE_SUBSCRIPTION_ID: ${{ secrets.AZURE_SUBSCRIPTION_ID_PROD }}
```

---

### GitHub Environments — Deployment Protection

Environments replace ADO approval gates. Configure in **Repo → Settings → Environments**.

**Environment: `prod`**
- Required reviewers: `@platform-team` (any 1 of 3)
- Deployment branches: `main` only (no feature branches to prod)
- Wait timer: 5 minutes (cooling-off period)
- Environment secrets: prod-specific `AZURE_CLIENT_ID_PROD` etc.

**Subject claim in federated credential must reference the environment:**
```
repo:myorg/myapp:environment:prod
```
This means only a workflow running against the `prod` environment can authenticate — a branch or PR cannot impersonate it.

---

### Terraform via GitHub Actions

```yaml
name: Terraform Plan and Apply

on:
  pull_request:
    paths: ['infra/**']
  push:
    branches: [main]
    paths: ['infra/**']

permissions:
  id-token: write
  contents: read
  pull-requests: write     # To post plan as PR comment

jobs:
  terraform:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: infra/

    steps:
    - uses: actions/checkout@v4

    - uses: azure/login@v2
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

    - uses: hashicorp/setup-terraform@v3
      with:
        terraform_version: "1.7.5"

    - name: Terraform Init
      run: |
        terraform init \
          -backend-config="resource_group_name=rg-tfstate" \
          -backend-config="storage_account_name=sttfstate001" \
          -backend-config="container_name=tfstate" \
          -backend-config="key=${{ github.event.repository.name }}.tfstate"

    - name: Terraform Format Check
      run: terraform fmt -check -recursive

    - name: Terraform Validate
      run: terraform validate

    - name: Terraform Plan
      id: plan
      run: terraform plan -var-file=environments/${{ github.ref == 'refs/heads/main' && 'prod' || 'dev' }}.tfvars -out=tfplan
      continue-on-error: true   # Let the next step post the failure as a comment

    - name: Post Plan to PR
      if: github.event_name == 'pull_request'
      uses: actions/github-script@v7
      with:
        script: |
          const plan = `${{ steps.plan.outputs.stdout }}`;
          github.rest.issues.createComment({
            issue_number: context.issue.number,
            owner: context.repo.owner,
            repo: context.repo.repo,
            body: `### Terraform Plan\n\`\`\`\n${plan}\n\`\`\``
          })

    - name: Terraform Apply
      if: github.ref == 'refs/heads/main' && github.event_name == 'push'
      run: terraform apply -auto-approve tfplan
```

---

### Matrix Builds — Multi-Region / Multi-Environment

```yaml
jobs:
  deploy-multi-region:
    strategy:
      matrix:
        region: [uksouth, westeurope]
        fail-fast: false              # Don't cancel other regions on one failure
    runs-on: ubuntu-latest
    environment: prod-${{ matrix.region }}
    steps:
    - run: echo "Deploying to ${{ matrix.region }}"
    - uses: azure/arm-deploy@v2
      with:
        resourceGroupName: rg-myapp-prod-${{ matrix.region }}
        template: infra/main.bicep
        parameters: "location=${{ matrix.region }}"
```

---

### Deploy to AKS

```yaml
- name: Set AKS context
  uses: azure/aks-set-context@v4
  with:
    resource-group: rg-myapp-prod
    cluster-name: aks-myapp-prod

- name: Deploy to Kubernetes
  uses: azure/k8s-deploy@v5
  with:
    namespace: myapp
    manifests: |
      k8s/deployment.yaml
      k8s/service.yaml
    images: |
      crmyappprod.azurecr.io/myapp/api:${{ github.sha }}
    strategy: blue-green        # or canary, rolling
    traffic-split-method: pod
```

---

### Self-Hosted Runners on Azure

**Option 1 — VMSS runner pool (scalable, recommended):**
```yaml
# Register runner on VMSS — GitHub will scale based on queue depth
# Use GitHub Enterprise Cloud or GitHub Actions Runner Controller (ARC)

# ARC (Actions Runner Controller) on AKS:
helm install arc \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller \
  -n arc-systems --create-namespace

helm install arc-runner-set \
  oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set \
  -n arc-runners --create-namespace \
  --set githubConfigUrl="https://github.com/myorg" \
  --set githubConfigSecret.github_token="${{ secrets.GITHUB_TOKEN }}"
```

**Use self-hosted runner in workflow:**
```yaml
runs-on: self-hosted        # or runs-on: [self-hosted, linux, azure]
```

---

### Essential Actions Reference

| Action | Purpose |
|---|---|
| `azure/login@v2` | OIDC Azure auth |
| `azure/arm-deploy@v2` | Deploy Bicep/ARM |
| `azure/webapps-deploy@v3` | Deploy to App Service |
| `azure/k8s-deploy@v5` | Deploy to AKS (blue/green, canary) |
| `azure/aks-set-context@v4` | Configure kubectl for AKS |
| `azure/cli@v2` | Run `az` commands |
| `hashicorp/setup-terraform@v3` | Install Terraform |
| `bridgecrewio/checkov-action@master` | Run Checkov IaC scan |
| `actions/upload-artifact@v4` | Share build outputs between jobs |
| `actions/download-artifact@v4` | Consume shared build outputs |
| `actions/cache@v4` | Cache dependencies (npm, pip, Go) |

---

### Best Practices

- Use OIDC everywhere — no stored client secrets
- Scope federated credentials to `environment:prod` not just `ref:main` — stricter security
- Pin action versions to a commit SHA in security-sensitive workflows: `azure/login@abc1234`
- Use `concurrency` to cancel superseded runs: `concurrency: { group: deploy-prod, cancel-in-progress: false }`
- Store per-environment secrets in GitHub Environments, not repository secrets
- Reusable workflows live in a dedicated `platform` repo — product repos never own shared logic
- Always `continue-on-error: true` on plan steps so failures post as PR comments rather than silently failing
