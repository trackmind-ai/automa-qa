# 02: Markdown tables to cases (known-good)
Input: `02-input.md` (two `##` headings, each with a table; 4 cases).
Command: `node scripts/pipeline/extract_cases.js 02-input.md 02-output.json`
Output: `02-output.json`. Real captured output. 2 features (Shopping cart: 3 cases, Checkout: 1 case), no warnings. This must pass.
