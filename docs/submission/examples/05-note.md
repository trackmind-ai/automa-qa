# 05: text with no test cases (known-bad, must be refused)
Input: `05-input-junk.txt` (three ordinary sentences, no table, no steps).
Command: `node scripts/pipeline/extract_cases.js 05-input-junk.txt x.json`
Output: `05-output.txt`. Real captured output: `ERROR: No test cases found.` and exit code 1. The parser does not invent cases from prose. No output file was written.
