# Azure Management Groups

Product package for **Azure Management Groups** in the ZeroBias catalog. Azure management groups are a Microsoft Azure governance feature. They organize subscriptions into a hierarchy so policy and access can be applied across many subscriptions.

## Key capabilities

| Capability | What it does |
|---|---|
| Hierarchy | Groups subscriptions under a root management group and nested groups. |
| Policy inheritance | Applies Azure Policy assignments to all subscriptions below a group. |
| Access inheritance | Applies Azure RBAC role assignments down the hierarchy. |

## Official resources

| Resource | Link |
|---|---|
| Documentation | https://learn.microsoft.com/en-us/azure/governance/management-groups/overview |
| REST API reference | https://learn.microsoft.com/en-us/rest/api/managementgroups/ |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-microsoft-azure-managementgroups` |
| Package code | `microsoft.azure.managementgroups` |
| Files | `index.yml` (product metadata), `logo.svg` |
