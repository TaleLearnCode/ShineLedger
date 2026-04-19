# Infrastructure as Code (Terraform)

This directory contains **Terraform modules** for provisioning and managing ShineLedger infrastructure on Azure.

## Structure

```
infrastructure/
├── terraform/
│   ├── modules/
│   │   ├── container_apps/    # Container Apps module (services)
│   │   ├── cosmos_db/         # Cosmos DB module
│   │   ├── blob_storage/      # Blob Storage module
│   │   ├── event_grid/        # Event Grid module
│   │   ├── service_bus/       # Service Bus module
│   │   ├── redis/             # Redis Cache module
│   │   ├── monitoring/        # Application Insights, Log Analytics
│   │   ├── api_mgmt/          # API Management module
│   │   └── variables.tf       # Shared variables
│   ├── environments/
│   │   ├── dev/               # Development environment (Terraform backend, vars)
│   │   ├── staging/           # Staging environment
│   │   └── prod/              # Production environment
│   └── README.md
└── scripts/
    ├── deploy.sh              # Deployment helper script
    ├── destroy.sh             # Destroy infrastructure (careful!)
    └── setup-state.sh         # Initialize Terraform backend
```

## Prerequisites

- **Terraform** >= 1.5
- **Azure CLI** authenticated: `az login`
- **Subscription access** with Owner or Contributor role

## Deploying Infrastructure

### 1. Initialize Backend (First Time)

```bash
cd infrastructure/terraform
./scripts/setup-state.sh dev
# Creates storage account for Terraform state
```

### 2. Deploy to Environment

```bash
cd infrastructure/terraform/environments/dev
terraform init
terraform plan -var-file="terraform.tfvars"
terraform apply -var-file="terraform.tfvars"
```

### 3. Retrieve Outputs

```bash
terraform output
# Displays endpoints, connection strings, etc.
```

## Modules

| Module | Purpose |
|--------|---------|
| **container_apps** | Deploy microservices to Container Apps with auto-scaling |
| **cosmos_db** | Provision Cosmos DB with collections and indexing |
| **blob_storage** | Create Blob Storage for image/file storage |
| **event_grid** | Set up Event Grid topics and subscriptions |
| **service_bus** | Provision Service Bus namespace and queues |
| **redis** | Deploy Redis Cache for session/cache storage |
| **monitoring** | Application Insights and Log Analytics workspace |
| **api_mgmt** | API Management for throttling, authentication |

## Environment Variables

Set before deploying:

```bash
export ARM_SUBSCRIPTION_ID="your-subscription-id"
export ARM_TENANT_ID="your-tenant-id"
export ARM_CLIENT_ID="your-client-id"
export ARM_CLIENT_SECRET="your-client-secret"
```

Or use `az account set --subscription <id>` and authenticate with `az login`.

## Best Practices

- **Never commit secrets:** Use Azure Key Vault or `terraform.tfvars.local` (in .gitignore)
- **Plan before apply:** Always run `terraform plan` first
- **State file security:** Store `.tfstate` in secure backend (Azure Storage with encryption)
- **Modular design:** Each resource gets its own module for reusability
- **Naming conventions:** Resources follow `{app}-{env}-{resource}` (e.g., `shineledger-dev-cosmosdb`)

## Destroying Infrastructure

⚠️ **Use caution!**

```bash
cd infrastructure/terraform/environments/dev
terraform destroy -var-file="terraform.tfvars"
# Type "yes" to confirm
```

This deletes all resources defined in Terraform. Data in databases is also deleted.

---

See individual module READMEs for configuration details.
