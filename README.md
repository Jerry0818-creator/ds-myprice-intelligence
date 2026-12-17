# ds-01 : myprice-intelligence
The main objective to build an open-source C++ data analytics engine that processes Malaysian food price data, identifies unusual price movements, compares prices across states, and generates statistical insights to help people understand the cost of living in Malaysia, isn't to build machine learning model. It's to demonstrate that I can turn raw data into reliable, useful information using c++

directory layout:
ds-myprice-intelligence/
│
├── .env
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
│       │       ├── price_record.hpp
│       │       ├── csv_reader.hpp
│       │       ├── statistics.hpp
│       │       └── anomaly_detector.hpp
│       │
│       └── src/
│           ├── csv_reader.cpp
│           ├── statistics.cpp
│           └── anomaly_detector.cpp
│
├── tests/
│   └── test_statistics.cpp
│
├── docs/
│   ├── architecture.md
│   └── methodology.md
│
└── reports/
