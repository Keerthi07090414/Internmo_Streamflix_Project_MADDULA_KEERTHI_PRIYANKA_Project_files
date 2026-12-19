# StreamFlix Phase 1 — Data Quality Report

Generated: 2026-11-24 23:25

## Dataset scope
- Tables analysed: 6
- Total source rows: 979,000

## Findings
- No validation failures were identified in the configured checks.

## Cleaning performed
- Trimmed whitespace in text fields and converted empty strings to missing values.
- Parsed date, numeric and Boolean fields to analysis-ready data types.
- Removed exact duplicate rows only from exported cleaned copies; raw files remain unchanged.

See `table_profile.csv`, `missing_values_by_column.csv`, and `validation_results.csv` for the full audit trail.