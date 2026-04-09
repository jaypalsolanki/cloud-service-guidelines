# Azure cloud resource naming specification

A solid naming convention keeps Azure environments **organized, searchable, and scalable**. Combine **consistent names**, **resource-specific patterns**, and **tags**; document exceptions and review periodically.

## General Azure naming rules

These rules apply to many Azure resources. **Always confirm** limits for each resource type in [Azure resource naming rules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules).

| Rule | Guidance |
|------|----------|
| Characters | Prefer **lowercase letters**, **numbers**, and **hyphens** only where the resource type allows hyphens. This avoids case-sensitivity issues and keeps CLI and portal output uniform. |
| Start and end | Names must **start and end** with a **letter or number**, not a hyphen or other separator. |
| Hyphens | **No consecutive hyphens** (`--`); use a single hyphen as a segment delimiter. |
| Length | As a **rule of thumb**, aim for **under ~24 characters** when practical so names stay compatible across services and tooling. If the official maximum for a resource is shorter, **follow Microsoft’s limit**. |
| Abbreviations | Use abbreviations **only when they stay clear**: for example `env` (environment: `dev`, `test`, `prod`), `reg` or region slug (`eastus`, `westeu`), `app` (application), `svc` (service). |

### Common abbreviation examples

| Token | Meaning | Example values |
|-------|---------|----------------|
| env | Environment | `dev`, `test`, `prod` |
| Region | Azure region (no spaces) | `eastus`, `westeu` |
| app | Application or service name | `myapp`, `paymentservice` |

---

## Resource-specific naming conventions

Use the formats below for clarity and consistency. Replace `{app or service name}`, `{environment}`, `{region}`, and other placeholders with your standardized tokens.

| Resource | Format | Example | Notes |
|----------|--------|---------|--------|
| Resource group | `rg-{app or service name}-{environment}-{region}` | `rg-myapp-prod-eastus` | Identifies app/service, environment, and region. |
| App Service | `app-{app name}-{environment}-{region}-{instance number}` | `app-mywebsite-dev-westeu-001` | Instance number distinguishes multiple deployments. |
| Service principal | `sp-{app or service name}-{purpose}-{environment}` | `sp-myapp-deploy-prod` | States purpose and environment. |
| User-assigned managed identity | `id-{app or service name}-{purpose}-{environment}` | `id-myapp-dataaccess-test` | Reflects purpose and environment. |
| Key Vault | `kv-{app or service name}-{environment}-{region}` | `kv-paymentservice-prod-eastus` | Globally unique name required; check Key Vault naming rules. |
| Secret (in Key Vault) | `secret-{app or service name}-{description}` | `secret-myapp-dbconnection` | Descriptive; indicates use within the app. |
| Storage account | `st{app or service name}{environment}{region}` | `stmyappdeveastus` | **Globally unique**; **lowercase letters and numbers only** (no hyphens); length limit applies. |
| Azure SQL Database | `sql-{app or service name}-{environment}-{region}` | `sql-customerdb-prod-westeu` | Differentiates by app, environment, region. |
| Azure Functions | `func-{app or service name}-{function name}-{environment}` | `func-imageprocessor-resize-dev` | Includes function name for specificity. |
| Azure Container Registry | `cr{app or service name}{environment}` | `crmyappprod` | **Globally unique**; concise alphanumeric form per registry constraints. |
| Virtual network | `vnet-{app or service name}-{environment}-{region}` | `vnet-myapp-prod-eastus` | Ties VNet to app, env, region. |
| Subnet | `snet-{purpose}-{environment}` | `snet-web-prod` | Purpose within the network (for example `web`, `app`, `data`). |
| Network security group | `nsg-{associated resource}-{environment}-{region}` | `nsg-websubnet-prod-eastus` | Links NSG to protected resource; includes env and region. |
| Cosmos DB account | `cosmos-{app or service name}-{environment}-{region}` | `cosmos-socialmedia-dev-westeu` | Account name must satisfy Cosmos DB constraints. |
| Azure Kubernetes Service (AKS) | `aks-{app or service name}-{environment}-{region}` | `aks-myapp-prod-eastus` | Cluster name must meet AKS naming rules. |
| Logic App | `logic-{app or service name}-{process name}-{environment}` | `logic-orderprocessing-emailnotification-prod` | Process name clarifies workflow role. |
| Event Hubs namespace / hub | `evh-{app or service name}-{event type}-{environment}` | `evh-telemetry-ingest-prod` | Event type clarifies traffic pattern. |
| Service Bus namespace / entity | `sb-{app or service name}-{purpose}-{environment}` | `sb-notifications-queue-dev` | Purpose reflects role (queue, topic, etc.). |

---

## Azure DevOps pipeline naming

| Type | Format | Example | Notes |
|------|--------|---------|--------|
| Build pipeline | `build-{projectName}` | `build-example-app-api` | Identifies pipeline type and application or repo. |
| Release pipeline | `release-{projectName}-{environmentName}` | `release-example-app-ui-dev` | Includes target environment. |

Use the same `projectName` and `environmentName` tokens as in Azure resources where possible so people can correlate pipelines with deployed infrastructure.

---

## Resource tagging

Tags add metadata for **organization**, **cost management**, and **governance**. Apply them consistently at scale.

### Minimum (from internal specification)

| Tag name | Example | Purpose |
|----------|---------|---------|
| `app_name` | `example-app-api` | Primary application or service identifier. |

### Recommended for enterprise scale

The following align many organizations’ **finops** and **security** programs. Adopt names your tenant already uses in policy; keep **casing consistent** (for example always `Environment`, not mixed `env` and `Environment`).

| Tag name | Example | Purpose |
|----------|---------|---------|
| `Environment` | `prod` | Stage or lifecycle. |
| `Application` | `example-app-api` | May mirror `app_name` or supersede it if you standardize on one key. |
| `CostCenter` | `CC-12345` | Chargeback or showback. |
| `Owner` or `ManagedBy` | `team-platform@example.com` | Contact or owning team. |

Enforce mandatory tags with [Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/overview) where appropriate.

---

## Best practices for consistency and scaling

1. **Names plus tags:** Use **names** for quick human recognition in the portal and shell; use **tags** for reports, policies, and automation that span subscriptions.
2. **Resource groups as boundaries:** Group resources with a shared lifecycle into one resource group (`rg-...`) to simplify deployments and blast-radius control.
3. **Infrastructure as Code:** Keep **logical names in IaC** aligned with deployed **Azure resource names** so drift is obvious in code review.
4. **One convention, documented exceptions:** If a service forbids hyphens or enforces a shorter name, follow the platform and **document** the deviation in your workload README or central registry.
5. **Periodic review:** Revisit abbreviations and tags after landing zone changes, new regions, or mergers so naming stays enterprise-wide consistent.

---

## Related documentation

- [Azure resource naming rules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules)
- [Recommended abbreviations for Azure resources](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations) (Cloud Adoption Framework)
- [Define your tagging strategy](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/decision-guides/resource-tagging/) (Cloud Adoption Framework)
