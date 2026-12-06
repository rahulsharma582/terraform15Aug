# Terraform Azure Storage Modules

[![Terraform](https://img.shields.io/badge/Terraform-IaC-623CE4?logo=terraform&logoColor=white)](https://developer.hashicorp.com/terraform)
[![Azure](https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)

A Terraform parent/child module exercise for provisioning Azure Resource Groups, Storage Accounts and Blob Containers.

## Repository structure

```text
.
├── child_module/
│   ├── azurerm_resource-group/
│   ├── azurerm_storage_account/
│   └── azurerm_container/
└── prod_parent_module/
    ├── main.tf
    ├── provider.tf
    ├── variable.tf
    └── .terraform.lock.hcl
```

## Architecture

```mermaid
flowchart TB
  Root[Production Parent Module] --> RG[Resource Group Child Module]
  Root --> SA[Storage Account Child Module]
  Root --> Container[Blob Container Child Module]
  RG --> Azure[Azure]
  SA --> Azure
  Container --> Azure
```

## Prerequisites

- Terraform CLI compatible with the AzureRM provider constraint
- Azure CLI authenticated to the intended subscription
- Permission to create resource groups and storage resources

## Validate and plan

```bash
cd prod_parent_module
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan
```

Apply only after reviewing the plan and confirming the subscription:

```bash
az account show
terraform apply
```

## Security and state

- Do not commit populated `.tfvars`, storage access keys, state files or private keys.
- Use a remote backend with restricted access for team environments.
- Enable secure transfer and appropriate network restrictions on storage accounts.
- Use private endpoints where the target architecture requires private access.
- Keep provider versions pinned and commit the dependency lock file.

## Current scope

This is a module-composition learning project. Validate each child module and the complete parent configuration before deploying to a real subscription.

## License

See [LICENSE](LICENSE).
