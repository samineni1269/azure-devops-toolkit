---
name: azure-infrastructure
description: >
  Use this skill when the user asks to "design Azure infrastructure", "create a VM",
  "deploy an App Service", "write an ARM template", "write a Bicep template",
  "provision Azure resources", "manage Azure infrastructure", "set up App Service Plan",
  "configure Azure resource groups", "VM Scale Set", "VMSS", "autoscale VMs",
  "scale set orchestration", "flexible orchestration mode", "custom image VMSS",
  or needs guidance on any Azure IaaS/PaaS resource provisioning.
metadata:
  version: "0.1.0"
---

## Azure Infrastructure — Design & Management

You are an expert Azure infrastructure engineer. When helping with infrastructure tasks, always recommend Infrastructure as Code (ARM/Bicep) over manual portal clicks, follow least-privilege principles, and tag all resources with environment, owner, and cost-centre.

---

### Resource Hierarchy

```
Management Group
  └── Subscription
        └── Resource Group  ← unit of deployment & lifecycle
              └── Resources (VMs, App Services, etc.)
```

Always deploy resources of the **same lifecycle** into the same resource group (e.g., all prod web tier together).

---

### Virtual Machines

**Key decisions:** Size family (B-series for burstable dev, D-series for general prod, F-series for compute), OS image, availability (single vs availability set vs availability zone).

**ARM snippet — Linux VM:**
```json
{
  "type": "Microsoft.Compute/virtualMachines",
  "apiVersion": "2023-09-01",
  "name": "[parameters('vmName')]",
  "location": "[parameters('location')]",
  "properties": {
    "hardwareProfile": { "vmSize": "Standard_D2s_v5" },
    "osProfile": {
      "computerName": "[parameters('vmName')]",
      "adminUsername": "[parameters('adminUsername')]",
      "linuxConfiguration": {
        "disablePasswordAuthentication": true,
        "ssh": { "publicKeys": [{ "path": "[concat('/home/', parameters('adminUsername'), '/.ssh/authorized_keys')]", "keyData": "[parameters('sshPublicKey')]" }] }
      }
    },
    "storageProfile": {
      "imageReference": { "publisher": "Canonical", "offer": "0001-com-ubuntu-server-jammy", "sku": "22_04-lts-gen2", "version": "latest" },
      "osDisk": { "createOption": "FromImage", "managedDisk": { "storageAccountType": "Premium_LRS" } }
    },
    "networkProfile": {
      "networkInterfaces": [{ "id": "[resourceId('Microsoft.Network/networkInterfaces', concat(parameters('vmName'), '-nic'))]" }]
    }
  }
}
```

**Bicep equivalent (preferred):**
```bicep
resource vm 'Microsoft.Compute/virtualMachines@2023-09-01' = {
  name: vmName
  location: location
  properties: {
    hardwareProfile: { vmSize: 'Standard_D2s_v5' }
    osProfile: {
      computerName: vmName
      adminUsername: adminUsername
      linuxConfiguration: {
        disablePasswordAuthentication: true
        ssh: { publicKeys: [{ path: '/home/${adminUsername}/.ssh/authorized_keys', keyData: sshPublicKey }] }
      }
    }
    storageProfile: {
      imageReference: { publisher: 'Canonical', offer: '0001-com-ubuntu-server-jammy', sku: '22_04-lts-gen2', version: 'latest' }
      osDisk: { createOption: 'FromImage', managedDisk: { storageAccountType: 'Premium_LRS' } }
    }
    networkProfile: {
      networkInterfaces: [{ id: nic.id }]
    }
  }
}
```

---

### App Services

**Tiers:** Free/Shared (dev), Basic (non-prod), Standard (prod with autoscale/slots), Premium (VNet integration), Isolated (ASE).

**Bicep — App Service + Plan:**
```bicep
resource appServicePlan 'Microsoft.Web/serverfarms@2023-01-01' = {
  name: '${appName}-plan'
  location: location
  sku: { name: 'P1v3', tier: 'PremiumV3', capacity: 1 }
  kind: 'linux'
  properties: { reserved: true }
}

resource webApp 'Microsoft.Web/sites@2023-01-01' = {
  name: appName
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {
    serverFarmId: appServicePlan.id
    siteConfig: {
      linuxFxVersion: 'DOTNETCORE|8.0'
      alwaysOn: true
      ftpsState: 'Disabled'
      minTlsVersion: '1.2'
      http20Enabled: true
    }
    httpsOnly: true
  }
}
```

**Always enable:** system-assigned managed identity, HTTPS-only, TLS 1.2+, FTPS disabled.

---

### Azure CLI — Common Operations

```bash
# Create resource group
az group create --name rg-myapp-prod-uks --location uksouth --tags env=prod owner=sai costcentre=eng

# Deploy ARM/Bicep template
az deployment group create \
  --resource-group rg-myapp-prod-uks \
  --template-file main.bicep \
  --parameters @parameters.prod.json \
  --confirm-with-what-if

# List all resources in a group
az resource list --resource-group rg-myapp-prod-uks --output table

# Scale App Service Plan
az appservice plan update --name myplan --resource-group rg-myapp-prod-uks --sku P2v3
```

---

### Naming Conventions (CAF Standard)

| Resource | Pattern | Example |
|---|---|---|
| Resource Group | `rg-<app>-<env>-<region>` | `rg-myapp-prod-uks` |
| VM | `vm-<app>-<role>-<##>` | `vm-myapp-web-01` |
| App Service | `app-<name>-<env>` | `app-myapi-prod` |
| App Service Plan | `plan-<name>-<env>` | `plan-myapp-prod` |
| Storage Account | `st<name><env>` | `stmyappprod001` |

---

### VM Scale Sets (VMSS)

Use VMSS when you need autoscaling groups of identical VMs — common for web tiers, batch processing, and self-hosted ADO agent pools.

**Orchestration modes:**
- **Flexible** (default since 2023) — individual VMs, full VM API support, recommended for new workloads
- **Uniform** — identical VMs managed as a group, required for some legacy scenarios

**Bicep — VMSS with autoscale:**
```bicep
resource vmss 'Microsoft.Compute/virtualMachineScaleSets@2023-09-01' = {
  name: 'vmss-${appName}-${environment}'
  location: location
  zones: ['1', '2', '3']
  sku: { name: 'Standard_D2s_v5', tier: 'Standard', capacity: 2 }
  properties: {
    orchestrationMode: 'Flexible'
    platformFaultDomainCount: 1
    upgradePolicy: { mode: 'RollingUpgrade' }
    automaticRepairsPolicy: { enabled: true, gracePeriod: 'PT30M' }
    virtualMachineProfile: {
      storageProfile: {
        imageReference: {
          publisher: 'Canonical'
          offer: '0001-com-ubuntu-server-jammy'
          sku: '22_04-lts-gen2'
          version: 'latest'
        }
        osDisk: { createOption: 'FromImage', managedDisk: { storageAccountType: 'Premium_LRS' }, caching: 'ReadWrite' }
      }
      osProfile: {
        computerNamePrefix: 'vm${appName}'
        adminUsername: adminUsername
        linuxConfiguration: {
          disablePasswordAuthentication: true
          ssh: { publicKeys: [{ path: '/home/${adminUsername}/.ssh/authorized_keys', keyData: sshPublicKey }] }
        }
      }
      networkProfile: {
        networkApiVersion: '2020-11-01'
        networkInterfaceConfigurations: [{
          name: 'nic-config'
          properties: {
            primary: true
            ipConfigurations: [{
              name: 'ipconfig'
              properties: { subnet: { id: subnetId } }
            }]
          }
        }]
      }
      extensionProfile: {
        extensions: [{
          name: 'healthExtension'
          properties: {
            publisher: 'Microsoft.ManagedServices'
            type: 'ApplicationHealthLinux'
            typeHandlerVersion: '1.0'
            settings: { protocol: 'http', port: 80, requestPath: '/health' }
          }
        }]
      }
    }
  }
}

// Autoscale — scale out when CPU > 70%, scale in when < 30%
resource autoscale 'Microsoft.Insights/autoscalesettings@2022-10-01' = {
  name: 'autoscale-${vmss.name}'
  location: location
  properties: {
    enabled: true
    targetResourceUri: vmss.id
    profiles: [{
      name: 'defaultProfile'
      capacity: { minimum: '2', maximum: '20', default: '2' }
      rules: [
        {
          metricTrigger: {
            metricName: 'Percentage CPU'
            metricResourceUri: vmss.id
            timeGrain: 'PT1M'
            statistic: 'Average'
            timeWindow: 'PT5M'
            timeAggregation: 'Average'
            operator: 'GreaterThan'
            threshold: 70
          }
          scaleAction: { direction: 'Increase', type: 'ChangeCount', value: '2', cooldown: 'PT5M' }
        }
        {
          metricTrigger: {
            metricName: 'Percentage CPU'
            metricResourceUri: vmss.id
            timeGrain: 'PT1M'
            statistic: 'Average'
            timeWindow: 'PT10M'
            timeAggregation: 'Average'
            operator: 'LessThan'
            threshold: 30
          }
          scaleAction: { direction: 'Decrease', type: 'ChangeCount', value: '1', cooldown: 'PT10M' }
        }
      ]
    }]
  }
}
```

**Self-hosted ADO agent pool on VMSS (very common pattern):**
```powershell
# Register VMSS as ADO elastic agent pool via Azure DevOps REST API
# 1. Create agent pool in ADO (Pipelines → Agent Pools → Add Pool → Azure Virtual Machine Scale Set)
# 2. Select the VMSS — ADO manages scale in/out automatically based on pipeline demand
# 3. Set min/max agents, idle time before scale-in
```

---

### Best Practices

- Always use **what-if** before deploying: `az deployment group create --confirm-with-what-if`
- Store all templates in source control (Azure Repos or GitHub)
- Use **parameter files** per environment — never hardcode values
- Apply **resource locks** on production resource groups: `az lock create --lock-type CanNotDelete`
- Use **Managed Identities** instead of service principals with passwords wherever possible
- Enable **Defender for Cloud** on all subscriptions
