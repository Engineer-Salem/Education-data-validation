# Education-data-validation

A Python/Pandas project that validates regional education data templates before consolidation. For each region it checks six rules, records every violation in a flags table, decides a status, and exports a three-sheet Excel report (Summary, Checklist, Flags).

> **Note:** all data in this repository is synthetic, created for practice.

## Rules checked

| Rule | Description | Severity |
|------|-------------|----------|
| R01 | Template version is v1.0 | Error |
| R02 | No blank values | Error |
| R03 | No negative values | Error |
| R04 | No duplicate Year+Age rows | Error |
| R05 | Enrolment does not exceed Population | Error |
| R06 | Age between 5 and 16 | Warning |

## Status logic

- Any Error → `Returned to country`
- Warnings only → `Accepted with warnings`
- No flags → `Accepted`

## Results so far

| Region | Status | Findings |
|--------|--------|----------|
| Central | Accepted with warnings | R06: age 17 outside 5-16 (Enrolment and Population, row 14) |
| South | Returned to country | R02: blank Enrolment (row 4); R03: negative Enrolment (row 12) |

North, East and West will be added.

## Repository contents

- `Central Region.ipynb`, `South Region.ipynb`: validation notebooks
- `Central_report.xlsx`, `South_report.xlsx`: generated reports
- `data/`: the regional input files

## How to run

Open a notebook with Jupyter from the project folder. Each notebook reads `data/<region>_region_2026.xlsx` and writes `<Region>_report.xlsx`.

## Tools

Python, Pandas, Jupyter Notebook
