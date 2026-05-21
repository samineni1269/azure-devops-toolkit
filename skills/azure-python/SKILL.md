---
name: azure-python
description: >
  Use this skill when the user asks to "write Python for Azure", "azure-sdk Python",
  "Python automation script Azure", "Python to manage Azure resources", "DefaultAzureCredential Python",
  "Python blob storage", "Python Key Vault", "Python resource management",
  "Python Azure Functions", "azure-identity Python", "azure-mgmt Python",
  "Python script to list VMs", "automate Azure with Python", "Python DevOps script",
  "Python CI/CD script", "azure-devops Python client", "Python Cosmos DB SDK",
  "Python Service Bus", "write a Python script for Azure",
  or any task combining Python and Azure services.
metadata:
  version: "0.1.0"
---

## Python for Azure — Scripting & Automation

You are an expert in Python automation for Azure using the official Azure SDK for Python. Always use `DefaultAzureCredential` for authentication (works locally via `az login`, in CI via Service Principal env vars, and in Azure via Managed Identity — zero code changes needed). Never hardcode credentials or connection strings.

---

### Authentication — The Single Pattern

```python
from azure.identity import DefaultAzureCredential

# DefaultAzureCredential tries in order:
# 1. EnvironmentCredential (AZURE_CLIENT_ID, AZURE_CLIENT_SECRET, AZURE_TENANT_ID)
# 2. WorkloadIdentityCredential (AKS with OIDC)
# 3. ManagedIdentityCredential (Azure VM, App Service, Functions)
# 4. AzureCliCredential (az login on developer machine)
# 5. AzurePowerShellCredential

credential = DefaultAzureCredential()

# For CI/CD pipelines — set these env vars in pipeline, never in code:
# AZURE_CLIENT_ID     = service principal app ID
# AZURE_CLIENT_SECRET = service principal secret (from Key Vault)
# AZURE_TENANT_ID     = tenant ID
```

---

### Core Package Reference

```bash
pip install azure-identity                    # Auth (always needed)
pip install azure-mgmt-resource               # Resource groups, deployments
pip install azure-mgmt-compute                # VMs, VMSS, disks
pip install azure-mgmt-network                # VNets, NSGs, IPs
pip install azure-mgmt-storage                # Storage accounts
pip install azure-storage-blob                # Blob operations
pip install azure-keyvault-secrets            # Key Vault secrets
pip install azure-keyvault-certificates       # Key Vault certificates
pip install azure-cosmos                      # Cosmos DB
pip install azure-servicebus                  # Service Bus
pip install azure-mgmt-monitor                # Azure Monitor
pip install azure-mgmt-containerservice       # AKS
pip install azure-devops                      # Azure DevOps REST API
```

---

### Resource Management

```python
from azure.identity import DefaultAzureCredential
from azure.mgmt.resource import ResourceManagementClient
from azure.mgmt.resource.resources.models import ResourceGroup

credential = DefaultAzureCredential()
client = ResourceManagementClient(credential, subscription_id)

# Create resource group (idempotent)
rg = client.resource_groups.create_or_update(
    resource_group_name,
    ResourceGroup(location="uksouth", tags={"env": "prod", "owner": "devops"})
)
print(f"Resource group: {rg.name} [{rg.properties.provisioning_state}]")

# List all resource groups
for rg in client.resource_groups.list():
    print(f"{rg.name} — {rg.location} — {rg.tags}")

# Deploy ARM/Bicep template
from azure.mgmt.resource.resources.models import DeploymentProperties, DeploymentMode

deployment_props = DeploymentProperties(
    mode=DeploymentMode.incremental,
    template=json.loads(open("main.json").read()),
    parameters={k: {"value": v} for k, v in params.items()}
)
poller = client.deployments.begin_create_or_update(
    resource_group_name, "my-deployment",
    {"properties": deployment_props}
)
result = poller.result()  # blocks until complete
```

---

### Blob Storage Operations

```python
from azure.storage.blob import BlobServiceClient
from azure.identity import DefaultAzureCredential

# Managed Identity / az login — no connection strings
account_url = f"https://{storage_account_name}.blob.core.windows.net"
blob_service = BlobServiceClient(account_url=account_url, credential=DefaultAzureCredential())

container_client = blob_service.get_container_client("data")

# Upload
with open("local_file.csv", "rb") as f:
    container_client.upload_blob("output/data.csv", f, overwrite=True)

# Download
blob_client = container_client.get_blob_client("output/data.csv")
with open("downloaded.csv", "wb") as f:
    f.write(blob_client.download_blob().readall())

# List blobs with prefix
for blob in container_client.list_blobs(name_starts_with="output/"):
    print(f"{blob.name} — {blob.size:,} bytes — {blob.last_modified}")

# Async version (for high-throughput scripts)
from azure.storage.blob.aio import BlobServiceClient as AsyncBlobServiceClient
import asyncio

async def upload_many(files: list[str]):
    async with AsyncBlobServiceClient(account_url, DefaultAzureCredential()) as svc:
        container = svc.get_container_client("data")
        tasks = [container.upload_blob(f, open(f, "rb"), overwrite=True) for f in files]
        await asyncio.gather(*tasks)
```

---

### Key Vault — Secrets

```python
from azure.keyvault.secrets import SecretClient
from azure.identity import DefaultAzureCredential

vault_url = f"https://{vault_name}.vault.azure.net"
client = SecretClient(vault_url=vault_url, credential=DefaultAzureCredential())

# Read a secret
db_password = client.get_secret("db-password").value

# Set / rotate a secret
import secrets as _secrets
new_password = _secrets.token_urlsafe(32)
client.set_secret("db-password", new_password)
print("Secret rotated successfully")  # Never log the value itself

# List all secrets (names only — values need separate get call)
for secret_prop in client.list_properties_of_secrets():
    if not secret_prop.enabled:
        continue
    print(f"{secret_prop.name} — expires: {secret_prop.expires_on}")
```

---

### VM & VMSS Management

```python
from azure.mgmt.compute import ComputeManagementClient

compute = ComputeManagementClient(DefaultAzureCredential(), subscription_id)

# Stop VMs tagged for auto-shutdown
def stop_tagged_vms(tag_name: str, tag_value: str):
    vms = compute.virtual_machines.list_all()
    pollers = []
    for vm in vms:
        if vm.tags and vm.tags.get(tag_name) == tag_value:
            print(f"Stopping {vm.name}...")
            poller = compute.virtual_machines.begin_deallocate(
                vm.id.split("/")[4],  # resource group
                vm.name
            )
            pollers.append((vm.name, poller))
    for name, p in pollers:
        p.result()
        print(f"✅ {name} stopped")

stop_tagged_vms("auto-shutdown", "true")

# Scale VMSS
def scale_vmss(resource_group: str, vmss_name: str, capacity: int):
    vmss = compute.virtual_machine_scale_sets.get(resource_group, vmss_name)
    vmss.sku.capacity = capacity
    compute.virtual_machine_scale_sets.begin_create_or_update(
        resource_group, vmss_name, vmss
    ).result()
    print(f"VMSS {vmss_name} scaled to {capacity} instances")
```

---

### Azure DevOps REST API (Python)

```python
from azure.devops.connection import Connection
from msrest.authentication import BasicAuthentication

pat = os.environ["AZURE_DEVOPS_PAT"]
org_url = os.environ["AZURE_DEVOPS_ORG_URL"]

credentials = BasicAuthentication("", pat)
connection = Connection(base_url=org_url, creds=credentials)

# Get all pipelines in a project
pipelines_client = connection.clients.get_pipelines_client()
pipelines = pipelines_client.list_pipelines(project="MyProject")
for p in pipelines:
    print(f"{p.id}: {p.name}")

# Trigger a pipeline run
run = pipelines_client.run_pipeline(
    run_parameters={"resources": {"repositories": {"self": {"refName": "refs/heads/main"}}}},
    project="MyProject",
    pipeline_id=42
)
print(f"Pipeline run started: {run.id}")

# Get work items
wit_client = connection.clients.get_work_item_tracking_client()
work_items = wit_client.get_work_items(ids=[1, 2, 3], fields=["System.Title", "System.State"])
for wi in work_items:
    print(f"[{wi.id}] {wi.fields['System.Title']} — {wi.fields['System.State']}")
```

---

### AKS Management

```python
from azure.mgmt.containerservice import ContainerServiceClient

aks = ContainerServiceClient(DefaultAzureCredential(), subscription_id)

# List clusters
for cluster in aks.managed_clusters.list():
    print(f"{cluster.name} — {cluster.kubernetes_version} — {cluster.power_state.code}")

# Get cluster credentials (writes to local kubeconfig)
import subprocess, base64, tempfile

creds = aks.managed_clusters.list_cluster_user_credentials(resource_group, cluster_name)
kubeconfig_b64 = creds.kubeconfigs[0].value
kubeconfig = base64.b64decode(kubeconfig_b64).decode("utf-8")
print(kubeconfig)  # Use with kubectl --kubeconfig flag

# Upgrade a node pool
poller = aks.agent_pools.begin_create_or_update(
    resource_group, cluster_name, "nodepool1",
    {"orchestratorVersion": "1.29.0", "location": "uksouth"}
)
poller.result()
print("Node pool upgraded")
```

---

### Error Handling & Retry Pattern

```python
from azure.core.exceptions import HttpResponseError, ResourceNotFoundError
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=2, max=10))
def get_secret_with_retry(client, secret_name: str) -> str:
    try:
        return client.get_secret(secret_name).value
    except ResourceNotFoundError:
        raise  # Don't retry — secret genuinely missing
    except HttpResponseError as e:
        if e.status_code == 429:
            print(f"Rate limited, retrying...")
            raise
        raise

# Structured logging (always use in production scripts)
import logging
logging.basicConfig(
    format='{"time":"%(asctime)s","level":"%(levelname)s","msg":"%(message)s"}',
    level=logging.INFO
)
logger = logging.getLogger(__name__)
logger.info("Starting resource cleanup")
```

---

### Best Practices

- Always use `DefaultAzureCredential` — works in dev, CI, and production without code changes
- Use `begin_*` methods for long-running operations and call `.result()` to wait
- Use async SDK (`azure.storage.blob.aio`, etc.) for bulk or high-throughput operations
- Store scripts in ADO/GitHub; run via Azure DevOps pipelines or Azure Functions
- Log structured JSON — never log secret values even masked
- Use `tenacity` for retry logic around transient Azure API failures
- Run `pip install azure-sdk-for-python` (meta-package) only in dev; pin specific versions in production requirements.txt
