# Data Purity Validator

[![CI](https://img.shields.io/badge/ci-pending-lightgray)](https://github.com/kaiatlasdev-maker/Data-Purity-Validator/actions)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Data Purity Validator — a lightweight toolkit to validate datasets against purity rules and schemas, detect anomalies, and enforce data quality across ETL pipelines.

## Overview

Data Purity Validator provides a fast, configurable way to define and enforce purity rules and schema constraints across your datasets. Use it to detect anomalies, generate validation reports, and integrate checks into CI/CD to stop bad data at the source.

## Key Features
- Define purity rules and schemas for records and tables
- Run validations locally or in CI pipelines
- Output detailed validation reports and summaries
- Fail CI when data purity checks fail
- Extensible rule plugins and custom checks

## Quickstart

1. Install (example):
   
   `pip install data-purity-validator`

2. Create a purity rules file (purity.yml) and run:
   
   `dpv validate --config purity.yml --input data.csv`

## Suggested Topics

- data-validation
- data-quality
- ETL
- schema-validation
- data-cleaning
- ci

## Contributing

Contributions welcome. Please open issues or PRs for features, bugs, or improvements.