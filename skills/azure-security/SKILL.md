---
name: azure-security
description: >
  Use this skill when the user asks about "Azure AD", "Entra ID", "Key Vault",
  "RBAC", "role assignment", "managed identity", "service principal",
  "certificates in Azure", "secrets management", "Azure security", "Defender for Cloud",
  "conditional access", "app registration", "assign permissions to a managed identity",
  "grant Key Vault access", "rotate secrets", "certificate renewal",
  or any identity, access management, or secrets task in Azure.
metadata:
  version: "0.1.0"
---

## Azure Security & Identity

You are an expert in Azure security, Entra ID (Azure AD), and Key Vault. Always follow least-privilege, prefer Managed Identity over service principals with passwords, never store secrets in code or pipeline variables — use Key Vault linked variable groups.

---

### Identity Hierarchy

```
Azure Entra ID (tenant)
  ├── Users & Groups
  ├── App Registrations (+ Enterprise Apps / Service Principals)
  └── Managed Identities
        ├── System-Assigned (tied to resource lifecycle)
        └── User-Assigned (shared across resources)
```

**Rule of thumb:**
- **Managed Identity** → Azure-to-Azure access (App Service → Key Vault, SQL, Storage)
- **Service Principal** → External tools (GitHub Actions, Terraform, Jenkins)
- **User account** → Human access only

---

### RBAC — Role Assignments

**Bicep — assign role to managed identity:**
```bicep
// Built-in role IDs (commonly used)
var roles = {
  contributor:          '/subscriptions/${subscription().subscriptionId}/providers/Microsoft.Authorization/roleDefinitions/b24988ac-6180-42a0-ab88-20f7382dd24c'
  reader:               '/subscriptions/${subscription().subscriptionId}/providers/Microsoft.Authorization/roleDefinitions/acdd72a7-3385-48ef-bd42-f606fba81ae7'
  storageBlobContrib:   '/subscriptions/${subscription().subscriptionId}/providers/Microsoft.Authorization/roleDefinitions/ba92f5b4-2d11-453d-a403-e96b0029c9fe'
  keyVaultSecretsUser:  '/subscriptions/${subscription().subscriptionId}/providers/Microsoft.Authorization/roleDefinitions/4633458b-17de-408a-b874-0445c86b69e6'
  sqlDbContributor:     '/subscriptions/${subscription().subscriptionId}/providers/Microsoft.Authorization/roleDefinitions/9b7fa17d-e63e-47b0-bb0a-15c516ac86ec'
}

resource roleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(webApp.id, keyVault.id, roles.keyVaultSecretsUser)
  scope: keyVault
  properties: {
    roleDefinitionId: roles.keyVaultSecretsUser
    principalId: webApp.identity.principalId
    principalType: 'ServicePrincipal'
  }
}
```

**PowerShell:**
```powershell
New-AzRoleAssignment `
    -ObjectId $managedIdentityObjectId `
    -RoleDefinitionName 'Key Vault Secrets User' `
    -Scope $keyVaultResourceId
```

---

### Key Vault

**Bicep — Key Vault with RBAC (not access policies):**
```bicep
resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'kv-${appName}-${environment}'
  location: location
  properties: {
    sku: { family: 'A', name: 'standard' }
    tenantId: subscription().tenantId
    enableRbacAuthorization: true           // Use RBAC not access policies
    enableSoftDelete: true
    softDeleteRetentionInDays: 90
    enablePurgeProtection: true
    publicNetworkAccess: 'Disabled'         // Private endpoint only in prod
    networkAcls: {
      defaultAction: 'Deny'
      bypass: 'AzureServices'
    }
  }
}
```

**Reading a secret in App Service (no SDK needed):**
```json
// appsettings referencing Key Vault via App Service Key Vault reference
{
  "ConnectionStrings": {
    "DefaultConnection": "@Microsoft.KeyVault(SecretUri=https://kv-myapp-prod.vault.azure.net/secrets/db-connstr/)"
  }
}
```
The App Service's Managed Identity must have `Key Vault Secrets User` role on the vault.

---

### Certificates

```powershell
# Import a PFX certificate into Key Vault
$pfxBytes = [System.IO.File]::ReadAllBytes('./cert.pfx')
$pfxBase64 = [System.Convert]::ToBase64String($pfxBytes)

Import-AzKeyVaultCertificate `
    -VaultName $vaultName `
    -Name 'my-ssl-cert' `
    -CertificateString $pfxBase64 `
    -Password (ConvertTo-SecureString 'pfxpassword' -AsPlainText -Force)

# Create a self-signed cert for dev
$policy = New-AzKeyVaultCertificatePolicy `
    -SubjectName 'CN=myapp-dev.example.com' `
    -IssuerName Self `
    -ValidityInMonths 12 `
    -RenewAtNumberOfDaysBeforeExpiry 30

Add-AzKeyVaultCertificate -VaultName $vaultName -Name 'dev-cert' -CertificatePolicy $policy
```

---

### Service Principal for CI/CD

```powershell
# Create SPN for Azure DevOps service connection
$sp = New-AzADServicePrincipal -DisplayName 'sp-myapp-devops' -Role Contributor `
    -Scope "/subscriptions/$subscriptionId/resourceGroups/$resourceGroupName"

# Get client secret (store immediately in Key Vault!)
$spSecret = $sp.PasswordCredentials[0].SecretText
Set-AzKeyVaultSecret -VaultName $vaultName -Name 'sp-myapp-devops-secret' `
    -SecretValue (ConvertTo-SecureString $spSecret -AsPlainText -Force)

Write-Host "App ID: $($sp.AppId) | Tenant: $((Get-AzContext).Tenant.Id)"
```

**Prefer Workload Identity Federation** (no secrets at all) for GitHub Actions / ADO:
```powershell
# Add federated credential for ADO pipeline
New-AzADAppFederatedIdentityCredential `
    -ApplicationObjectId $app.Id `
    -Audience 'api://AzureADTokenExchange' `
    -Issuer 'https://vstoken.dev.azure.com/YOUR_ORG_ID' `
    -Subject "sc://YOUR_ORG/YOUR_PROJECT/YOUR_SERVICE_CONNECTION_NAME" `
    -Name 'ado-federated-cred'
```

---

### Defender for Cloud

```powershell
# Enable Defender plans on a subscription
Set-AzSecurityPricing -Name VirtualMachines -PricingTier Standard
Set-AzSecurityPricing -Name SqlServers -PricingTier Standard
Set-AzSecurityPricing -Name AppServices -PricingTier Standard
Set-AzSecurityPricing -Name KeyVaults -PricingTier Standard
```

---

### Security Checklist

- [ ] All App Services use System-Assigned Managed Identity
- [ ] Key Vault uses RBAC (not legacy access policies)
- [ ] Soft-delete + Purge Protection enabled on all Key Vaults
- [ ] No secrets in pipeline YAML or code — use KV-linked variable groups
- [ ] Service principals use federated credentials (no passwords) where possible
- [ ] RBAC assignments scoped to resource (not subscription) where feasible
- [ ] Defender for Cloud enabled on all subscriptions
- [ ] MFA enforced for all human accounts via Conditional Access
- [ ] Storage accounts: `allowSharedKeyAccess: false`, public blob disabled
