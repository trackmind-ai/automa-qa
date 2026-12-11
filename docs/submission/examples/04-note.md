# 04: empty file (known-bad, must be refused)
Input: `04-input-empty.csv` (0 bytes).
Command: `node scripts/pipeline/extract_cases.js 04-input-empty.csv x.json`
Output: `04-output.txt`. Real captured output: `ERROR: ... is empty.` and exit code 1. No output file was written. It must not report success.
