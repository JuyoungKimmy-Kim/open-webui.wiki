# Sync from Upstream Workflow Guide

## Overview

This workflow syncs changes from the upstream repository (A) to the internal repository (B).

```
A (upstream) ──sync──> B (internal) ──deploy──> Server
```

## How to Run

1. Go to **Actions** tab
2. Select **Sync from Upstream**
3. Click **Run workflow**
4. Select options and run

## Options

| Option | Description |
|--------|-------------|
| `sync_type` | `main` - sync upstream main branch<br>`pr` - sync specific PR for testing |
| `pr_number` | PR number (required when sync_type is `pr`) |
| `dry_run` | `true` - simulation only (check for conflicts)<br>`false` - actual sync |

## Workflow Steps

```
1. Fetch upstream (A repo)
2. Create sync branch (sync/upstream-main or sync/pr-{number})
3. Squash merge upstream changes
4. Push branch to origin
5. Deploy to server (Docker Compose)
```

## Usage Scenarios

### Sync Upstream Main

Sync latest changes from upstream main branch.

1. Run workflow with:
   - sync_type: `main`
   - dry_run: `false`
2. After workflow completes, create PR manually from `sync/upstream-main` branch
3. Review and merge PR

### Test Upstream PR

Test an upstream PR in the internal environment before it's merged.

1. Run workflow with:
   - sync_type: `pr`
   - pr_number: `123`
   - dry_run: `false`
2. Verify deployment works correctly
3. If OK, create PR from `sync/pr-123` branch and merge

### Check for Conflicts (Dry Run)

Check if merge is possible without making any changes.

1. Run workflow with:
   - dry_run: `true`
2. If successful: "Merge possible (no conflict)"
3. If failed: "Conflict detected" - resolve manually

## Created Branches

| sync_type | Branch Name |
|-----------|-------------|
| main | `sync/upstream-main` |
| pr | `sync/pr-{number}` |

After workflow completes, manually create a PR from these branches to merge into main.

## Required Secrets

| Secret | Description |
|--------|-------------|
| `UPSTREAM_TOKEN` | PAT for upstream repo (A) with read access |
| `CICD_USERNAME` | SSH username for deployment server |
| `CICD_HOST` | Deployment server host |

## Troubleshooting

### Conflict Detected

1. Run with `dry_run: true` first to check
2. If conflict exists, manually resolve:
   ```bash
   git fetch upstream main
   git merge upstream/main
   # resolve conflicts
   git commit
   git push
   ```

### Already Up to Date

No new commits to sync. Upstream and internal repos are already in sync.
