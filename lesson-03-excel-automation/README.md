# Lesson 3: n8n Excel automation (read and write Excel files locally)

Video: https://youtu.be/ALFKeG2zhK8

`monthly-expense-check.json` reads `expenses-december.xlsx` (24 sample claims, all fake), flags every claim over $200 or without a receipt, and writes:
- `needs-review.xlsx`: the 8 flagged claims
- `expense-summary-<Month>.xlsx`: total and count per person

## Use it
1. Copy `expenses-december.xlsx` into your `n8n-files` folder (see lesson 1).
2. In n8n: **Workflows > Import from file** and pick `monthly-expense-check.json`.
3. Click **Execute workflow**. The two new files appear in the same folder.

Tested end to end (8 claims flagged, 5 people summarised).
