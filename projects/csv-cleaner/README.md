# CSV Cleaner

![Status](https://img.shields.io/badge/status-planning-64748b)
![Data](https://img.shields.io/badge/data-CSV_Cleaning-16a34a)
![Python](https://img.shields.io/badge/Python-Tooling-2563eb)

## Project Overview

CSV Cleaner is a lightweight data cleaning tool for CSV and spreadsheet-style files. It is designed to help users quickly normalize messy data, detect common issues, and produce clean outputs for reporting or system import.

## Background

Business data often arrives in inconsistent formats: duplicated rows, mixed date formats, missing values, extra spaces, invalid phone numbers, or inconsistent column names.

This project focuses on building a simple but practical tool that handles these common problems.

## My Goal

- Build a reusable data cleaning workflow
- Support common business data quality checks
- Generate clean files and issue reports
- Make data preparation faster and more reliable

## Tech Stack

- Python
- pandas
- CSV / Excel processing
- Data validation
- Command-line workflow
- Future: web UI, rule configuration, batch processing

## System Architecture

```text
Raw CSV File
      ↓
Schema Detection
      ↓
Cleaning Rules
      ↓
Validation Checks
      ↓
Clean Output + Issue Report
```

## Features

- Remove duplicate rows
- Trim extra spaces
- Normalize column names
- Detect missing values
- Standardize dates and numeric fields
- Export cleaned data
- Generate issue summary

## Challenges

- Supporting flexible input formats
- Avoiding destructive cleaning decisions
- Making validation rules easy to understand
- Balancing automation with manual review
- Designing outputs suitable for business users

## Results

This project is in the planning stage. The first milestone is a command-line version that cleans one CSV file and produces both a cleaned file and an issue report.

## Future Plan

- Add sample messy datasets
- Build core cleaning functions
- Add configurable rules
- Add batch cleaning support
- Add simple UI
- Add before-and-after examples

