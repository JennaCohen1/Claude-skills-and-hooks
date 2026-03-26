---
name: budget-modification-guard
description: Requires explicit user approval before any write to budget.xlsx — shows diff of proposed changes
project: budget-tracker
trigger: before-write
---

# Budget Modification Guard Hook

Safety net that intercepts any write to `data/budget.xlsx` and requires explicit user confirmation.

## Behavior

1. **Intercept**: Catches any attempt to write to `data/budget.xlsx`
2. **Diff**: Shows proposed changes in table format: Category | Current Value | Proposed Value | Change
3. **Confirm**: Requires user to type explicit approval (e.g., "yes", "approved")
4. **Block**: If user declines, write is cancelled and no changes are made

## Why

Budget amounts are the foundation of variance analysis. Accidental or unauthorized changes silently corrupt all downstream calculations. This hook ensures every budget change is deliberate and reviewed.

## Configuration

This is enforced at the Claude Code level via CLAUDE.md safety rules. The hook provides an additional programmatic guard:

```json
{
  "hooks": {
    "before-write": [
      {
        "pattern": "**/budget.xlsx",
        "command": "node scripts/budget-guard.js",
        "description": "Require approval before budget changes"
      }
    ]
  }
}
```
