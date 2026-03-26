# /add-source — Add New Secondary Data Source

Register a new secondary data source (e.g., Amazon, Target) that enriches YNAB transactions with granular item details.

## Steps

1. **Ask source name**: e.g., "Target", "Amazon"

2. **Create master folder**: `[Name]-Input-Data/` at project root

3. **Analyze sample file**: Ask user to place a sample CSV in the folder, then read it and show the column headers

4. **Map fields**: Ask the user which columns map to:
   - `item` — the granular item/product description (e.g., Target receipt line item)
   - `date` — transaction date
   - `amount` — transaction amount
   - Any other relevant fields

5. **Generate field mapping**: Write the secondary source config to `data/settings.json` under `secondarySources`

6. **Create parser**: Generate `lib/parsers/[name].js` with the field mapping

7. **Suggest initial rules**: Based on the sample data, propose categorization rules and show which YNAB categories they'd map to

8. **Register in settings**: Confirm the source appears in `data/settings.json`

## Important
- Each secondary source gets its own `[Name]-Input-Data/` folder
- The `item` field varies per source (Venmo="Note", Amazon="Product Name", Target="Description")
- Always show proposed rules and get approval before saving
