# Branching Strategy

ShineLedger uses a **feature-branch workflow** with `main` as the stable, production-ready branch.

## Branch Types

### `main`
- **Purpose:** Production-ready code
- **Protection:** Requires PR review and all CI checks to pass
- **Merging:** Squash-merge only (clean history)
- **Deployments:** Automatic deploy to staging on merge; manual to production

### Feature Branches
- **Naming:** `feature/[kebab-case-description]`
- **Example:** `feature/add-workflow-scheduler`, `feature/improve-inventory-ui`
- **Created from:** `main`
- **Protection:** None (local branch)
- **Deletion:** Delete after PR merge

### Bug Fix Branches
- **Naming:** `fix/[kebab-case-description]`
- **Example:** `fix/api-auth-bug`, `fix/cosmos-connection-leak`
- **Created from:** `main` (or `hotfix/` for production bugs)
- **Protection:** None (local branch)
- **Deletion:** Delete after PR merge

### Hotfix Branches
- **Naming:** `hotfix/[kebab-case-description]`
- **Example:** `hotfix/critical-payment-issue`
- **Created from:** `main`
- **Purpose:** Emergency production fixes
- **Merging:** Fast-track review (1 approval minimum, but expedited)
- **Deletion:** Delete after PR merge

### Release Branches (Future)
- **Naming:** `release/v[version]`
- **Example:** `release/v1.0.0`
- **Created from:** `main` (when ready to release)
- **Purpose:** Prepare release (bump versions, release notes, final testing)
- **Merging:** Merge back to `main` + tag
- **Deletion:** Keep for reference

## Workflow

### 1. Create Feature Branch

```bash
git checkout main
git pull origin main
git checkout -b feature/your-feature-name
```

### 2. Develop and Commit

```bash
# Make changes
git add .
git commit -m "Add new workflow scheduling feature"
git commit -m "Add unit tests for scheduler"
```

**Commit message guidelines:**
- Imperative mood ("Add feature" not "Added feature")
- Reference issues: "Fixes #42" or "Relates to #99"
- Keep messages descriptive but concise
- One logical change per commit (avoid mixing features/fixes)

### 3. Push and Create PR

```bash
git push origin feature/your-feature-name
# Navigate to GitHub and create PR
```

**PR Title:** Descriptive, matches commit theme (e.g., "Add workflow scheduler")

**PR Description:**
```markdown
## Changes
- Description of what changed
- How it was implemented

## Testing
- How to test locally
- Which tests pass

## Related Issues
Closes #42
Relates to #99

## Checklist
- [x] Tests pass locally
- [x] Code coverage >= 70%
- [x] Documentation updated
- [x] No linting errors
```

### 4. Code Review

- Minimum **1 approval** required
- All **CI checks must pass** (build, tests, coverage, linting)
- Address feedback and push additional commits (don't force-push during review)

### 5. Merge

- GitHub automatically squash-merges approved PRs to `main`
- Branch is automatically deleted
- Staging deployment begins (GitHub Actions)

### 6. Cleanup

```bash
git checkout main
git pull origin main
git branch -d feature/your-feature-name
```

## PR Requirements

| Requirement | Details |
|-------------|---------|
| **Branch** | Feature branch from `main` |
| **Commits** | Multiple commits encouraged (will be squashed) |
| **Approval** | At least 1 from team member with write access |
| **CI/CD** | All checks must pass (build, test, coverage, lint) |
| **Coverage** | Code coverage >= 70% |
| **Tests** | Unit tests for new logic; integration tests if touching service boundaries |
| **Linting** | No style violations (`dotnet format`) |
| **Docs** | Update README, API docs, or architecture docs if applicable |

## Protection Rules

The `main` branch is protected with:

✅ Require pull request reviews before merging (1 minimum)
✅ Require status checks to pass before merging (Build, Tests, Coverage)
✅ Require code to be up to date before merging
✅ Allow auto-merge (on approval)
✅ Delete head branches (automatic cleanup)
✅ Require branches to be up to date before merging

## Commit Message Format

Follow the **Conventional Commits** style for clarity:

```
[type]([scope]): [subject]

[body]

[footer]
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `refactor:` Code refactoring (no feature/bug change)
- `test:` Adding or updating tests
- `docs:` Documentation changes
- `chore:` Build, CI, dependencies (no code change)
- `style:` Code style changes (formatting, semicolons, etc.)

**Examples:**

```
feat(workflow): add scheduler service

Implements time-based workflow scheduling with cron expressions.
Integrates with Workflow Service for task creation.

Fixes #42
```

```
fix(api): resolve auth token expiry bug

Token refresh now properly extends expiry by 24 hours instead of
resetting to creation time.

Relates to #99
```

## Hotfix Workflow

For critical production bugs:

```bash
# Create hotfix from main
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug-fix

# Fix the bug, commit, test
git add .
git commit -m "fix(payment): resolve transaction validation bug"

# Create PR with [HOTFIX] tag in title
# PR should be reviewed and merged ASAP (expedited)

# After merge, also cherry-pick to release branches if needed
```

## Release Workflow (Future)

When preparing a release:

```bash
git checkout main
git pull origin main
git checkout -b release/v1.0.0

# Bump version numbers (package.json, csproj, etc.)
# Update CHANGELOG
# Final testing

git add .
git commit -m "chore: bump to v1.0.0"
git push origin release/v1.0.0

# Create PR to main
# After approval, merge and tag

git checkout main
git pull origin main
git tag v1.0.0
git push origin v1.0.0
```

## Questions?

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.
