# Deployment Scripts

This directory contains shell scripts for deployment automation.

## Scripts

### `deploy.sh`
Deploys code and infrastructure updates.

```bash
./deploy.sh dev   # Deploy to development
./deploy.sh staging  # Deploy to staging
./deploy.sh prod  # Deploy to production
```

### `destroy.sh`
Destroys infrastructure in an environment (use with caution).

```bash
./destroy.sh dev
```

### `setup-state.sh`
Initializes Terraform backend for state management.

```bash
./setup-state.sh dev
```

---

See [../terraform/README.md](../terraform/README.md) for infrastructure documentation.
