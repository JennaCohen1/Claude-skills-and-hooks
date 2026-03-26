# /budget-import — Monthly Budget Import

Import the latest month's transaction data from all sources and run the categorization engine.

## Steps

1. **Scan for new files**: Check all `*-Input-Data/` folders for new/unimported CSV files. Report what was found.

2. **Confirm with user**: Show the files to be imported and ask for confirmation before proceeding.

3. **Start-of-month check** (if this is a new month):
   - Read the prior month's output from `Output-Data/` to review performance
   - Ask: "Want to adjust any standard budget categories based on last month?"
   - Ask: "Any exceptional items to plan for this month?" (e.g., Birthday Party, House Repairs)
   - Create exceptional categories under "Large Exceptional Items" in `data/settings.json`

4. **Import primary data**: Parse YNAB CSV exports from `YNAB-Input-Data/` using `POST /api/import`

5. **Enrich from secondary sources**: Match Venmo (and other configured sources) to YNAB transactions

6. **Run categorization rules**: Apply rules from `data/settings.json` to resolve ambiguous categories

7. **Show summary**: Display income-statement view (budget vs actual vs variance) for the imported month

8. **Launch dashboard**: Open `http://localhost:3000` in browser

## Important
- NEVER auto-import without user confirmation
- Always show what will change before making changes
- If the server isn't running, start it first with `node server.js`
