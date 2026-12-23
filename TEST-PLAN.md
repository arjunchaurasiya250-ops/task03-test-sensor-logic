# Test Plan: Sensor Logic (synthetic test data only)

## Assumptions
- Valid range for `value` and `threshold`: 0 to 100 (assumed; the data
  dictionary gives no range or units). Practice data spans 6 to 92.
- Samples are expected every 1 hour. A larger timestamp gap means missing samples.
- Missing values are reported, never replaced.

## Test cases
| ID | Case | Input file | Expected |
|----|------|-----------|----------|
| T01 | Normal input | data/practice-data.csv | 24 rows: 11 NORMAL, 13 ALERT, 0 INVALID, 0 gaps |
| T02 | Missing value (empty field) | tests/missing-value.csv | SYN-0001 INVALID: missing value |
| T03 | Empty file (header only) | tests/empty.csv | ERROR: No data rows in input |
| T04 | Out-of-range high (value 150) | tests/range-high.csv | SYN-0003 INVALID: value out of range 0-100 |
| T05 | Out-of-range low (value -5) | tests/range-low.csv | SYN-0004 INVALID: value out of range 0-100 |
| T06 | Missing samples (time gap) | tests/gap.csv | Gap reported: 2 samples missing between SYN-0006 and SYN-0007 |