# Task 03: Test Sensor Logic

## Overview
Tests of the simulated sensor-monitor firmware (`simulator.py`), focused on
missing samples and out-of-range values. All data is synthetic (fictional practice case).

## Tools
Python 3.14 (standard library only), VS Code, Windows PowerShell, Snipping Tool/Paint for screenshots.

## Baseline
`simulator.py` is the Task 02 simulator. In this task I added:
- a range check (value and threshold must be within 0-100)
- a time-gap check that reports missing samples
- timestamp format validation

## Folder structure
- `simulator.py`: simulator code
- `TEST-PLAN.md`: definitions, assumptions and test cases
- `data/`: original input (`practice-data.csv`) and data dictionary, not edited
- `tests/`: synthetic test inputs (`SYN-*` records) and `validation.csv`
- `output/`: result files (`<input-name>-result.csv`)
- `evidence/`: test logs (`T01.txt` to `T06.txt`) and screenshots (`T01.png` to `T06.png`)

## How to reproduce
    python simulator.py
    python simulator.py tests\missing-value.csv
    python simulator.py tests\empty.csv
    python simulator.py tests\range-high.csv
    python simulator.py tests\range-low.csv
    python simulator.py tests\gap.csv

## Workflow (input to output)
1. Read the CSV and check that all required columns exist.
2. Validate each row (missing fields, timestamp format, sensor name, numeric values, range).
3. Assign a state: INVALID, ALERT (value > threshold) or NORMAL.
4. Check for time gaps between consecutive samples.
5. Save `output/<input-name>-result.csv` with added `state` and `errors` columns.

## Input fields
sample_id, timestamp, sensor, value, threshold, status

## Assumptions
- The data dictionary gives no units or valid range. I assumed 0-100 for
  `value` and `threshold`; practice data spans 6 to 92.
- Samples are expected every 1 hour. A larger timestamp gap means missing samples.
- Missing values are reported as INVALID and never replaced.
- `value` equal to `threshold` is NORMAL.
- `status` is kept unchanged and does not affect `state`.

## Test results
See `tests/validation.csv`. All 6 tests passed:

| ID | Case | Result |
|----|------|--------|
| T01 | Normal input (24 rows: 11 NORMAL, 13 ALERT, 0 INVALID, 0 gaps) | PASS |
| T02 | Missing value | PASS |
| T03 | Empty file (header only) | PASS |
| T04 | Out-of-range high (150) | PASS |
| T05 | Out-of-range low (-5) | PASS |
| T06 | Missing samples (2-sample time gap) | PASS |

## Limitations
- Simulation only: no real hardware, sensors or timing.
- The 0-100 range and 1-hour interval are assumptions, not from the data dictionary.
- Gap check assumes rows are sorted by time; duplicate sample IDs are not checked.
- A missing sample at the very start or end of a file cannot be detected.
- Test inputs `SYN-*` are synthetic and hand-written.