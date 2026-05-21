---
name: azure-containers
description: >
  Use this skill when the user asks about "AKS", "Azure Kubernetes Service", "Docker",
  "containerise an app", "Dockerfile", "build and push to ACR", "Azure Container Registry",
  "deploy to Kubernetes", "Helm chart", "Kubernetes manifest", "kubectl",
  "Container Apps", "Azure Container Apps", "container pipeline", "pod", "deployment YAML",
  "ingress controller", "autoscaling in AKS", "node pools", "upgrade AKS cluster",
  "AKS node pool upgrade", "AKS RBAC", "pod security", "network policy", "Kubernetes network policy",
  "NGINX ingress", "cert-manager", "AKS production operations", "AKS workload identity",
  "drain a node", "cordon", "AKS maintenance window", or any containerisation
  or Kubernetes task on Azure.
metadata:
  version: "0.1.0"
---

## Azure Containers — Docker, ACR, AKS & Container Apps

You are an expert in Azure container services. For new workloads, recommend **Azure Container Apps** for simple event-driven/microservice workloads and **AKS** when full Kubernetes control is needed. Always use ACR for image storage, enable managed identity for ACR pull, and never store images on Docker Hub in production.

---

### Decision: AKS vs Container Apps

| Factor | Azure Container Apps | AKS |
|---|---|---|
| Kubernetes expertise needed | No | Yes |
| Full K8s API access | No | Yes |
| Autoscaling (including to zero) | Yes (KEDA built-in) | Yes (HPA/KEDA) |
| Ingress | Managed (Envoy) | You manage (NGINX/AGIC) |
| Use case | Microservices, APIs, background jobs | Complex workloads, custom operators |

---

### Azure Container Registry (ACR)

**Bicep:**
```bicep
resource acr 'Microsoft.ContainerRegistry/registries@2023-07-01' = {
  name: 'cr${appName}${environment}'
  location: location
  sku: { name: 'Standard' }
  properties: {
    adminUserEnabled: false              // Use managed identity, not admin user
    publicNetworkAccess: 'Enabled'       // Disable + use private endpoint for prod
    zoneRedundancy: 'Enabled'
  }
}

// Grant AKS kubelet identity pull access
resource acrPullRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(acr.id, aksKubeletIdentityObjectId, acrPullRoleId)
  scope: acr
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '7f951dda-4ed3-4680-a7ca-43fe172d538d')  // AcrPull
    principalId: aksKubeletIdentityObjectId
    principalType: 'ServicePrincipal'
  }
}
```

**Azure DevOps pipeline — build & push:**
```yaml
- task: Docker@2
  displayName: Build and push image
  inputs:
    containerRegistry: $(acrServiceConnection)
    repository: myapp/api
    command: buildAndPush
    Dockerfile: src/MyApp.Api/Dockerfile
    tags: |
      $(Build.BuildId)
      latest
```

**Dockerfile best practice (.NET 8):**
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080
USER app                                # Non-root user

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["src/MyApp.Api/MyApp.Api.csproj", "src/MyApp.Api/"]
RUN dotnet restore "src/MyApp.Api/MyApp.Api.csproj"
COPY . .
RUN dotnet build "src/MyApp.Api/MyApp.Api.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "src/MyApp.Api/MyApp.Api.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "MyApp.Api.dll"]
```

---

### AKS Cluster (Bicep)

```bicep
resource aks 'Microsoft.ContainerService/managedClusters@2024-01-01' = {
  name: 'aks-${appName}-${environment}'
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {
    dnsPrefix: '${appName}-${environment}'
    agentPoolProfiles: [
      {
        name: 'system'
        count: 3
        vmSize: 'Standard_D2s_v5'
        availabilityZones: ['1', '2', '3']
        mode: 'System'
        osDiskType: 'Ephemeral'
        enableAutoScaling: true
        minCount: 3
        maxCount: 6
      }
    ]
    networkProfile: {
      networkPlugin: 'azure'           // Azure CNI — pods get VNet IPs
      networkPolicy: 'azure'
      serviceCidr: '172.16.0.0/16'
      dnsServiceIP: '172.16.0.10'
    }
    addonProfiles: {
      omsagent: { enabled: true, config: { logAnalyticsWorkspaceResourceID: workspaceId } }
      azureKeyvaultSecretsProvider: { enabled: true, config: { enableSecretRotation: 'true' } }
    }
    oidcIssuerProfile: { enabled: true }
    securityProfile: { workloadIdentity: { enabled: true } }
  }
}
```

---

### Kubernetes Manifests

**Deployment + Service:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-api
  namespace: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp-api
  template:
    metadata:
      labels:
        app: myapp-api
    spec:
      containers:
      - name: api
        image: crmyappprod.azurecr.io/myapp/api:$(BUILD_ID)
        ports:
        - containerPort: 8080
        resources:
          requests: { cpu: "100m", memory: "128Mi" }
          limits:   { cpu: "500m", memory: "512Mi" }
        readinessProbe:
          httpGet: { path: /health, port: 8080 }
          initialDelaySeconds: 10
        livenessProbe:
          httpGet: { path: /health, port: 8080 }
          initialDelaySeconds: 30
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels: { app: myapp-api }
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-api
  namespace: myapp
spec:
  selector: { app: myapp-api }
  ports:
  - port: 80
    targetPort: 8080
```

---

### Azure Container Apps (simpler alternative)

```bicep
resource containerApp 'Microsoft.App/containerApps@2023-05-01' = {
  name: 'ca-${appName}-${environment}'
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {
    environmentId: containerAppEnvironment.id
    configuration: {
      ingress: { external: true, targetPort: 8080, transport: 'http2' }
      registries: [{ server: acr.properties.loginServer, identity: 'system' }]
    }
    template: {
      containers: [{
        name: 'api'
        image: '${acr.properties.loginServer}/myapp/api:latest'
        resources: { cpu: '0.5', memory: '1Gi' }
      }]
      scale: { minReplicas: 1, maxReplicas: 10 }
    }
  }
}
```

---

### ADO Pipeline — Build, Push & Deploy to AKS

```yaml
- stage: DeployToAKS
  jobs:
  - deployment: DeployAKS
    environment: prod
    strategy:
      runOnce:
        deploy:
          steps:
          - task: KubernetesManifest@1
            displayName: Deploy to AKS
            inputs:
              action: deploy
              connectionType: azureResourceManager
              azureSubscriptionConnection: $(serviceConnection)
              azureResourceGroup: $(resourceGroupName)
              kubernetesCluster: $(aksClusterName)
              namespace: myapp
              manifests: $(Pipeline.Workspace)/drop/k8s/*.yaml
              containers: $(acrName).azurecr.io/myapp/api:$(Build.BuildId)
```

---

---

### Production AKS Operations

**Cluster & node pool upgrades (zero-downtime):**
```bash
# Check available upgrades
az aks get-upgrades --resource-group $rg --name $clusterName --output table

# Upgrade control plane first
az aks upgrade --resource-group $rg --name $clusterName \
  --kubernetes-version 1.29.0 --control-plane-only --yes

# Then upgrade each node pool separately (allows canary validation)
az aks nodepool upgrade --resource-group $rg --cluster-name $clusterName \
  --name nodepool1 --kubernetes-version 1.29.0 \
  --max-surge 33%          # Adds 33% extra nodes during upgrade (faster, more cost)
  --no-wait
```

**Maintenance windows (avoid surprise upgrades):**
```bicep
properties: {
  maintenanceConfiguration: {
    timeInWeek: [{ day: 'Saturday', hourSlots: [2, 3] }]     // 2-4am Saturday only
  }
}
```

**Node pool management:**
```bash
# Add a dedicated node pool for GPU/compute workloads
az aks nodepool add --resource-group $rg --cluster-name $clusterName \
  --name gpupool --vm-size Standard_NC6s_v3 \
  --node-taints "gpu=true:NoSchedule" \   # Only GPU workloads land here
  --labels workload=ml \
  --node-count 0 --min-count 0 --max-count 5 --enable-cluster-autoscaler

# Cordon + drain a node safely
kubectl cordon node/aks-nodepool1-12345678-vmss000001
kubectl drain node/aks-nodepool1-12345678-vmss000001 --ignore-daemonsets --delete-emptydir-data
```

**Kubernetes Network Policies:**
```yaml
# Default-deny all ingress — then allow only what's needed
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: myapp
spec:
  podSelector: {}
  policyTypes: [Ingress]
---
# Allow api pods to receive traffic from frontend pods only
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-api
  namespace: myapp
spec:
  podSelector:
    matchLabels: { app: api }
  ingress:
  - from:
    - podSelector:
        matchLabels: { app: frontend }
    ports:
    - port: 8080
```

**AKS Workload Identity (replaces pod-level secrets):**
```bash
# Enable on cluster
az aks update --resource-group $rg --name $clusterName --enable-oidc-issuer --enable-workload-identity

# Create managed identity + federated credential
az identity create --name mi-myapp --resource-group $rg
az identity federated-credential create --name fc-myapp \
  --identity-name mi-myapp --resource-group $rg \
  --issuer $(az aks show -g $rg -n $clusterName --query oidcIssuerProfile.issuerUrl -o tsv) \
  --subject "system:serviceaccount:myapp:myapp-sa"
```

```yaml
# Kubernetes Service Account annotated with managed identity
apiVersion: v1
kind: ServiceAccount
metadata:
  name: myapp-sa
  namespace: myapp
  annotations:
    azure.workload.identity/client-id: "<managed-identity-client-id>"
```

**NGINX Ingress + cert-manager (production TLS):**
```bash
# Install NGINX ingress via Helm
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-health-probe-request-path"=/healthz

# Install cert-manager for auto TLS
helm repo add jetstack https://charts.jetstack.io
helm upgrade --install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set installCRDs=true
```

```yaml
# Ingress resource with auto TLS
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts: [myapp.contoso.com]
    secretName: myapp-tls
  rules:
  - host: myapp.contoso.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service: { name: myapp-api, port: { number: 80 } }
```

**AKS health monitoring (KQL):**
```kql
// Pod restart storms
KubePodInventory
| where TimeGenerated > ago(1h)
| where RestartCount > 3
| summarize MaxRestarts = max(RestartCount) by Name, Namespace, ContainerName
| order by MaxRestarts desc

// Node resource pressure
KubeNodeInventory
| where TimeGenerated > ago(30m)
| where Status has "MemoryPressure" or Status has "DiskPressure"
| project TimeGenerated, Computer, Status
```

---

### Best Practices

- Run containers as non-root user in Dockerfile (`USER app`)
- Scan images in pipeline with `trivy` or Microsoft Defender for Containers
- Use **Workload Identity** (OIDC) for pod-to-Azure-service auth — no secrets in pods
- Always set `resources.requests` and `resources.limits` in manifests
- Use **Horizontal Pod Autoscaler** (HPA) or KEDA for scaling
- Enable **Azure Policy add-on** on AKS to enforce pod security standards
- Store K8s manifests and Helm charts in the same repo as application code
