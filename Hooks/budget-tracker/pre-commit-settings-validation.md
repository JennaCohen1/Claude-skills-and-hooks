---
name: pre-commit-settings-validation
description: Validates data/settings.json schema before any git commit — ensures categories exist, rules reference valid categories, no orphaned mappings
project: budget-tracker
trigger: pre-commit
---

# Pre-Commit Settings Validation Hook

Validates `data/settings.json` integrity before allowing a git commit.

## Checks

1. **Category groups exist** — all standard groups present (Bills, Needs, Wants, Large Exceptional Items, Income)
2. **Rules reference valid categories** — every rule's `resolvedCategoryGroup` and `resolvedCategory` map to real entries in `categoryGroups`
3. **No orphaned mappings** — secondary source `payeeMatch` values correspond to known payee patterns
4. **Accounts complete** — both `cash` and `credit` arrays exist and are non-empty

## Behavior

- **Pass**: commit proceeds normally
- **Fail**: commit blocked with specific error message identifying the invalid entry

## Configuration

Add to `.claude/settings.local.json`:
```json
{
  "hooks": {
    "pre-commit": [
      {
        "command": "node scripts/validate-settings.js",
        "description": "Validate settings.json schema"
      }
    ]
  }
}
```
