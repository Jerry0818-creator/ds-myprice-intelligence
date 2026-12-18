
# MYPrice Intelligence

> A C++26-based data analytics engine for analysing Malaysian food prices, identifying unusual price movements, and comparing regional price trends.

## Overview

MYPrice Intelligence is an individual open-source project focused on transforming raw Malaysian food price data into meaningful statistical insights.

The objective is to demonstrate practical data processing, statistical analysis, algorithm implementation, and software engineering using modern C++.

This project prioritises reliable data analysis over machine learning model development.

## Project Structure

```text
ds-myprice-intelligence/
│
├── .env.example
├── .gitignore
├── CMakeLists.txt
├── README.md
│
├── apps/
│   └── cli/
│       └── src/
│           └── main.cpp
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── samples/
│
├── labs/
│   ├── README.md
│   ├── 01-csv-experiments/
│   ├── 02-statistics-experiments/
│   └── 03-algorithm-experiments/
│
├── packages/
│   └── cpp-engine/
│       ├── CMakeLists.txt
│       ├── include/
│       │   └── myprice/
│       └── src/
│
├── tests/
│
├── docs/
│   ├── architecture.md
│   └── methodology.md
│
└── reports/
```

## Core Objectives

- Data ingestion and CSV processing
- Data validation and cleaning
- Descriptive statistical analysis
- Geographical price comparison
- Statistical anomaly detection
- Reproducible analytical reporting

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | C++ |
| Language Standard | C++26 |
| Build System | CMake |
| Version Control | Git |
| Data Format | CSV |
| Standard Library | C++ STL |

## Development Principles

1. Separation of responsibilities.
2. Explicit input and output contracts.
3. Reliable error handling.
4. Testable and maintainable components.
5. Performance measured through benchmarks.

## Raw data: At data/raw/csv/
1. price catcher (2022-2026,11): https://open.dosm.gov.my/data-catalogue/pricecatcher 
2. lookup_item : https://data.gov.my/data-catalogue/lookup_item
3. lookip_premise : https://data.gov.my/data-catalogue/lookup_premise

## Database:
DuckDB EDA

<img width="1912" height="801" alt="image" src="https://github.com/user-attachments/assets/48e29629-30cd-4aed-b698-cc52b9e4769c" />
2022-11 price : 
<img width="1912" height="860" alt="image" src="https://github.com/user-attachments/assets/50ca6c97-d137-4575-a53b-ee494a31ef06" />
2026-11 price :
<img width="1912" height="860" alt="image" src="https://github.com/user-attachments/assets/cef75779-845f-495a-a290-ca772274eea6" />



## Project Status

🚧 Currently under development.

## License

MIT License
