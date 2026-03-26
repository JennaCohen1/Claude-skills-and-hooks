# /budget-edit — Modify Budget Excel File

Safely modify the static budget file (`data/budget.xlsx`) with full diff preview and explicit approval.

## Steps

1. **Read current budget**: Load `data/budget.xlsx` and display current values in a table

2. **Ask what to change**: What categories need budget adjustments?

3. **Show diff preview**: Display the proposed changes clearly:
   ```
   Category                    | Current | Proposed | Change
   🛒 Groceries and cleaning  | $800    | $900     | +$100
   ```

4. **Get explicit approval**: Ask "Apply these changes? (yes/no)"

5. **Write changes**: Only after explicit "yes" — update `data/budget.xlsx`

6. **Git commit**: Commit the budget change with a descriptive message

## Safety Rules
- NEVER modify budget.xlsx without showing a diff preview first
- NEVER modify without explicit user approval
- Always commit changes to git for auditability
- Only modify the Monthly Budget column — never restructure categories here (use Settings tab for that)
