# Claude Skills and Hooks

Reusable Claude Code skills (slash commands) and hooks (automated guards) organized by project.

## Skills Index

| Skill | Description | Projects | Type |
|-------|-------------|----------|------|
| [budget-import](Skills/budget-tracker/budget-import.md) | Monthly budget import workflow — scan sources, import, categorize, summarize | `budget-tracker` | workflow |
| [budget-edit](Skills/budget-tracker/budget-edit.md) | Modify budget Excel with diff preview + explicit approval | `budget-tracker` | workflow |
| [add-source](Skills/budget-tracker/add-source.md) | Add new secondary data source (folder, parser, field mapping, rules) | `budget-tracker` | setup |
| [linkedin-job-extractor](Skills/linkedin-job-extractor/SKILL.md) | Extract job listings from LinkedIn alert emails → formatted Excel | `job-search` | extraction |
| [humanizer](Skills/humanizer/SKILL.md) | Remove AI writing patterns to sound more natural and human-written | `writing` | editing |

## Hooks Index

| Hook | Description | Projects | Trigger |
|------|-------------|----------|---------|
| [pre-commit-settings-validation](Hooks/budget-tracker/pre-commit-settings-validation.md) | Validate settings.json schema before commits | `budget-tracker` | pre-commit |
| [budget-modification-guard](Hooks/budget-tracker/budget-modification-guard.md) | Require approval before budget.xlsx changes | `budget-tracker` | before-write |

## Project Tags

| Tag | Description |
|-----|-------------|
| `budget-tracker` | Household budget tracking tool (YNAB companion) |
| `job-search` | LinkedIn job search automation |
| `writing` | Writing style and AI-pattern removal tools |

## Structure

```
Skills/
  budget-tracker/
    budget-import.md
    budget-edit.md
    add-source.md
  humanizer/
    SKILL.md
  linkedin-job-extractor/
    SKILL.md
Hooks/
  budget-tracker/
    pre-commit-settings-validation.md
    budget-modification-guard.md
```

## How to Use

### Skills
Copy the skill `.md` file to your project's `.claude/commands/` directory. The skill becomes available as a slash command (e.g., `/budget-import`).

### Hooks
Configure hooks in your project's `.claude/settings.local.json` using the configuration examples in each hook file.
