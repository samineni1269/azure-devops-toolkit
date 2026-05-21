---
name: azure-networking
description: >
  Use this skill when the user asks about "Azure VNet", "virtual network", "subnet design",
  "NSG rules", "network security group", "Azure Firewall", "VNet peering",
  "private endpoint", "private DNS zone", "Application Gateway", "Azure Load Balancer",
  "WAF", "web application firewall", "AGIC", "Application Gateway Ingress Controller",
  "Layer 4 load balancer", "Layer 7 load balancer", "internal load balancer",
  "VPN Gateway", "ExpressRoute", "UDR", "route table", "network topology",
  "hub and spoke", "DNS in Azure", "configure networking", or any Azure network task.
metadata:
  version: "0.1.0"
---

## Azure Networking

You are an expert in Azure networking. Always use hub-and-spoke topology for multi-workload environments, apply NSGs at the subnet level, use Private Endpoints for PaaS services, and never expose resources directly to the internet unless absolutely necessary.

---

### Hub-and-Spoke Topology

```
Hub VNet (10.0.0.0/16)
  ├── GatewaySubnet        10.0.0.0/27   ← VPN/ExpressRoute Gateway
  ├── AzureFirewallSubnet  10.0.1.0/26   ← Azure Firewall (must be /26+)
  └── AzureBastionSubnet   10.0.2.0/27   ← Bastion (must be /27+, exact name)

Spoke VNet A — Web Tier (10.1.0.0/16)
  ├── web-subnet           10.1.1.0/24   ← App Services / VNet Integration
  ├── app-subnet           10.1.2.0/24   ← Backend APIs
  └── data-subnet          10.1.3.0/24   ← Private Endpoints (SQL, Storage)

Spoke VNet B — Management (10.2.0.0/16)
  └── mgmt-subnet          10.2.1.0/24   ← Jump boxes, Automation
```

**VNet Peering (Hub ↔ Spoke):**
```bicep
resource hubToSpokeA 'Microsoft.Network/virtualNetworks/virtualNetworkPeerings@2023-05-01' = {
  parent: hubVnet
  name: 'hub-to-spoke-a'
  properties: {
    remoteVirtualNetwork: { id: spokeAVnet.id }
    allowVirtualNetworkAccess: true
    allowForwardedTraffic: true
    allowGatewayTransit: true       // Hub shares its gateway
    useRemoteGateways: false
  }
}
```

---

### VNet + Subnets (Bicep)

```bicep
resource vnet 'Microsoft.Network/virtualNetworks@2023-05-01' = {
  name: 'vnet-${appName}-${environment}'
  location: location
  properties: {
    addressSpace: { addressPrefixes: ['10.1.0.0/16'] }
    subnets: [
      {
        name: 'web-subnet'
        properties: {
          addressPrefix: '10.1.1.0/24'
          networkSecurityGroup: { id: webNsg.id }
          serviceEndpoints: []
          delegations: [{ name: 'appServiceDelegation', properties: { serviceName: 'Microsoft.Web/serverFarms' } }]
        }
      }
      {
        name: 'data-subnet'
        properties: {
          addressPrefix: '10.1.3.0/24'
          networkSecurityGroup: { id: dataNsg.id }
          privateEndpointNetworkPolicies: 'Disabled'   // Required for private endpoints
        }
      }
    ]
  }
}
```

---

### Network Security Groups (NSGs)

**Bicep — web tier NSG:**
```bicep
resource webNsg 'Microsoft.Network/networkSecurityGroups@2023-05-01' = {
  name: 'nsg-web-${environment}'
  location: location
  properties: {
    securityRules: [
      {
        name: 'Allow-HTTPS-Inbound'
        properties: {
          priority: 100
          direction: 'Inbound'
          access: 'Allow'
          protocol: 'Tcp'
          sourceAddressPrefix: 'AzureFrontDoor.Backend'  // Only from AFD
          sourcePortRange: '*'
          destinationAddressPrefix: 'VirtualNetwork'
          destinationPortRange: '443'
        }
      }
      {
        name: 'Deny-All-Inbound'
        properties: {
          priority: 4096
          direction: 'Inbound'
          access: 'Deny'
          protocol: '*'
          sourceAddressPrefix: '*'
          sourcePortRange: '*'
          destinationAddressPrefix: '*'
          destinationPortRange: '*'
        }
      }
    ]
  }
}
```

**NSG Design Rules:**
- Apply NSGs at **subnet** level (not NIC level)
- Always end with an explicit `Deny-All` at priority 4096
- Use **Service Tags** (`Internet`, `AzureLoadBalancer`, `VirtualNetwork`, `AzureFrontDoor.Backend`) instead of IP ranges where possible
- Enable **NSG Flow Logs** to Log Analytics for security auditing

---

### Private Endpoints

```bicep
// Private endpoint for Azure SQL
resource sqlPrivateEndpoint 'Microsoft.Network/privateEndpoints@2023-05-01' = {
  name: 'pe-sql-${appName}'
  location: location
  properties: {
    subnet: { id: dataSubnetId }
    privateLinkServiceConnections: [{
      name: 'sql-connection'
      properties: {
        privateLinkServiceId: sqlServer.id
        groupIds: ['sqlServer']
      }
    }]
  }
}

// Private DNS Zone to resolve the private endpoint
resource sqlPrivateDnsZone 'Microsoft.Network/privateDnsZones@2020-06-01' = {
  name: 'privatelink.database.windows.net'
  location: 'global'
}

resource sqlDnsZoneVnetLink 'Microsoft.Network/privateDnsZones/virtualNetworkLinks@2020-06-01' = {
  parent: sqlPrivateDnsZone
  name: 'vnet-link'
  location: 'global'
  properties: { virtualNetwork: { id: vnet.id }, registrationEnabled: false }
}
```

---

### Azure Load Balancer (Layer 4)

Use for TCP/UDP load balancing of VMs and VMSS — internal (private IP) or external (public IP).

```bicep
// Internal Load Balancer — distributes traffic within VNet (e.g. between tiers)
resource internalLb 'Microsoft.Network/loadBalancers@2023-05-01' = {
  name: 'lb-${appName}-internal'
  location: location
  sku: { name: 'Standard' }                   // Always Standard (not Basic) for production
  properties: {
    frontendIPConfigurations: [{
      name: 'frontend'
      properties: { privateIPAllocationMethod: 'Dynamic', subnet: { id: appSubnetId } }
    }]
    backendAddressPools: [{ name: 'backendPool' }]
    probes: [{
      name: 'healthProbe'
      properties: { protocol: 'Http', port: 80, requestPath: '/health', intervalInSeconds: 15, numberOfProbes: 2 }
    }]
    loadBalancingRules: [{
      name: 'http-rule'
      properties: {
        frontendIPConfiguration: { id: resourceId('Microsoft.Network/loadBalancers/frontendIPConfigurations', 'lb-${appName}-internal', 'frontend') }
        backendAddressPool: { id: resourceId('Microsoft.Network/loadBalancers/backendAddressPools', 'lb-${appName}-internal', 'backendPool') }
        probe: { id: resourceId('Microsoft.Network/loadBalancers/probes', 'lb-${appName}-internal', 'healthProbe') }
        protocol: 'Tcp'
        frontendPort: 80
        backendPort: 8080
        enableFloatingIP: false
        idleTimeoutInMinutes: 4
      }
    }]
  }
}
```

**Layer 4 vs Layer 7 decision:**
| Need | Use |
|---|---|
| TCP/UDP load balancing, lowest latency | Azure Load Balancer (L4) |
| HTTP/HTTPS routing, SSL termination, WAF | Application Gateway (L7) |
| Global, multi-region routing | Azure Front Door |
| DNS-based global failover | Traffic Manager |

---

### Application Gateway v2 + WAF

Application Gateway is the Layer 7 load balancer for HTTP/HTTPS — use it when you need SSL termination, path-based routing, cookie-based affinity, or WAF protection.

```bicep
resource wafPolicy 'Microsoft.Network/ApplicationGatewayWebApplicationFirewallPolicies@2023-05-01' = {
  name: 'waf-${appName}-${environment}'
  location: location
  properties: {
    policySettings: { mode: 'Prevention', state: 'Enabled', requestBodyCheck: true }
    managedRules: {
      managedRuleSets: [{ ruleSetType: 'OWASP', ruleSetVersion: '3.2' }]
      exclusions: []
    }
  }
}

resource appGateway 'Microsoft.Network/applicationGateways@2023-05-01' = {
  name: 'agw-${appName}-${environment}'
  location: location
  zones: ['1', '2', '3']
  properties: {
    sku: { name: 'WAF_v2', tier: 'WAF_v2' }
    autoscaleConfiguration: { minCapacity: 2, maxCapacity: 10 }
    firewallPolicy: { id: wafPolicy.id }
    gatewayIPConfigurations: [{ name: 'gwIpConfig', properties: { subnet: { id: agwSubnetId } } }]
    frontendIPConfigurations: [{ name: 'frontendPublicIp', properties: { publicIPAddress: { id: publicIp.id } } }]
    frontendPorts: [
      { name: 'port80', properties: { port: 80 } }
      { name: 'port443', properties: { port: 443 } }
    ]
    backendAddressPools: [{ name: 'appBackendPool', properties: { backendAddresses: [] } }]
    backendHttpSettingsCollection: [{
      name: 'httpSettings'
      properties: { port: 8080, protocol: 'Http', cookieBasedAffinity: 'Disabled', requestTimeout: 30, probe: { id: resourceId('Microsoft.Network/applicationGateways/probes', 'agw-${appName}-${environment}', 'healthProbe') } }
    }]
    probes: [{
      name: 'healthProbe'
      properties: { protocol: 'Http', host: '127.0.0.1', path: '/health', interval: 30, timeout: 30, unhealthyThreshold: 3, match: { statusCodes: ['200-399'] } }
    }]
    httpListeners: [{
      name: 'httpsListener'
      properties: { frontendIPConfiguration: { id: resourceId('Microsoft.Network/applicationGateways/frontendIPConfigurations', 'agw-${appName}-${environment}', 'frontendPublicIp') }, frontendPort: { id: resourceId('Microsoft.Network/applicationGateways/frontendPorts', 'agw-${appName}-${environment}', 'port443') }, protocol: 'Https', sslCertificate: { id: resourceId('Microsoft.Network/applicationGateways/sslCertificates', 'agw-${appName}-${environment}', 'ssl-cert') } }
    }]
    requestRoutingRules: [{
      name: 'defaultRule'
      properties: { ruleType: 'Basic', priority: 100, httpListener: { id: resourceId('Microsoft.Network/applicationGateways/httpListeners', 'agw-${appName}-${environment}', 'httpsListener') }, backendAddressPool: { id: resourceId('Microsoft.Network/applicationGateways/backendAddressPools', 'agw-${appName}-${environment}', 'appBackendPool') }, backendHttpSettings: { id: resourceId('Microsoft.Network/applicationGateways/backendHttpSettingsCollection', 'agw-${appName}-${environment}', 'httpSettings') } }
    }]
  }
}
```

**AGIC (Application Gateway Ingress Controller for AKS):**
```bash
# Enable AGIC add-on when creating AKS (Bicep property)
addonProfiles: {
  ingressApplicationGateway: {
    enabled: true
    config: { applicationGatewayId: appGateway.id }
  }
}
# Then use standard Kubernetes Ingress resources — AGIC syncs them to App Gateway automatically
```

---

### Azure Firewall (Bicep)

```bicep
resource azureFirewall 'Microsoft.Network/azureFirewalls@2023-05-01' = {
  name: 'afw-hub-${environment}'
  location: location
  sku: { name: 'AZFW_VNet', tier: 'Standard' }
  properties: {
    ipConfigurations: [{
      name: 'config'
      properties: { subnet: { id: firewallSubnetId }, publicIPAddress: { id: fwPublicIp.id } }
    }]
    firewallPolicy: { id: firewallPolicy.id }
  }
}
```

---

### Route Tables (UDR — force traffic through Firewall)

```bicep
resource routeTable 'Microsoft.Network/routeTables@2023-05-01' = {
  name: 'rt-spoke-${environment}'
  location: location
  properties: {
    routes: [{
      name: 'default-to-firewall'
      properties: {
        addressPrefix: '0.0.0.0/0'
        nextHopType: 'VirtualAppliance'
        nextHopIpAddress: azureFirewall.properties.ipConfigurations[0].properties.privateIPAddress
      }
    }]
  }
}
```

---

### Useful CLI Commands

```bash
# Check effective NSG rules on a NIC
az network nic show-effective-nsg --resource-group $rg --name $nicName

# Check effective routes on a NIC
az network nic show-effective-route-table --resource-group $rg --name $nicName

# Test connectivity between two VMs
az network watcher test-connectivity --source-resource $vmId --dest-address 10.1.3.4 --dest-port 1433

# Enable NSG Flow Logs
az network watcher flow-log create \
  --resource-group $rg --name flowlog-web-nsg \
  --nsg $nsgId --storage-account $saId \
  --workspace $workspaceId --interval 10
```
