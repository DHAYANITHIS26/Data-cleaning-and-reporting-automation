# DataClean.AI - Automated Data Analyst & Reporting Suite

A professional, portfolio-grade data analyst web application that automates data profiling, cleaning, exploratory visual analysis, and multi-format reporting.

Built using **Python (Flask, Pandas, NumPy, OpenPyXL, ReportLab)** and **JavaScript (Plotly.js, Bootstrap 5)**, this system enables analysts to upload raw datasets, run customizable preprocessing pipelines, interact with dynamic business intelligence dashboard widgets, and export stylized audit reports.

---

## 🌟 Key Features

1. **Secure Ingestion & Profiling**:
   - Accepts CSV, XLS, and XLSX file formats.
   - Computes unique SHA-256 content hashes for datasets to maintain data lineage.
   - Profiles shape, memory footprint, inferred data types (Numeric, Datetime, Boolean, Categorical), missing value counts, and cardinality.
   - Measures an initial **Data Quality Score (out of 100)**.
2. **Granular Cleaning Pipelines**:
   - **Duplicates**: Instant detection and removal of duplicate rows.
   - **Imputations**: Handles missing numeric and categorical cells using mean, median, mode, or custom specified values.
   - **Outliers**: Identifies continuous variables outliers using Interquartile Range (IQR) or Standard Deviations (Z-score) thresholds, offering options to flag or drop rows.
   - **Text Standardization**: Trims leading/trailing spaces, standardizes casing (UPPER, lower, Title), and strips invalid characters.
   - **Temporal Alignments**: Detects date fields in varied formats and parses them to standardized ISO formats.
3. **Interactive Visual Dashboard**:
   - Built with **Plotly.js** for high performance.
   - Cards showing key KPIs (rows cleaned, outliers removed, accuracy increases, nulls remaining).
   - Dynamic charts: Histograms, Box plots, Scatter plots, Heatmaps, and Composition pie/bar charts.
   - Real-time column axes selection and selectors.
4. **Automated Audit Reports**:
   - **PDF Report (ReportLab)**: Multi-page cover-designed report containing executive summaries, comparative stats grids, operational logs, and embedded charts.
   - **Excel Report (OpenPyXL)**: Styled headers, zebra-striped rows, auto-fit columns, and a separate summary dashboard sheet.
   - **HTML Report**: Responsive standalone print page template.
5. **Database Audit Logging**:
   - Powered by **SQLite** to maintain a persistent audit trail of cleaning steps, rows modified, and export history.

---

## 📁 Project Architecture

```text
DataCleaningAutomation/
├── app.py                      # Main Flask Controller
├── database.db                 # SQLite audit logs database (auto-created)
├── requirements.txt            # Package list (Flask, Pandas, OpenPyXL, etc.)
├── README.md                   # Project documentation
├── dataset/
│   ├── generate_mock_data.py   # Script to generate dirty customer dataset
│   └── raw_customer_data.csv   # Pre-generated test dataset
├── uploads/                    # Stores cached raw dataset CSV uploads
├── cleaned_data/               # Stores cleaned dataset CSV results
├── reports/                    # Stores generated Excel, PDF, and HTML assets
├── utils/
│   ├── cleaning.py             # Profiles schemas and cleans nulls/outliers/strings
│   ├── helper.py               # Manages SQLite connections and logs
│   ├── report_generator.py     # Generates Excel sheets, HTML templates, and PDFs
│   └── visualization.py        # Heads-up matplotlib rendering engine
├── templates/
│   ├── base.html               # Shared layout (Bootstrap, sidebar, loaders)
│   ├── upload.html             # Drag-and-drop upload and schema profile previews
│   ├── dashboard.html          # Interactive Plotly.js charts and column filters
│   ├── report.html             # Deliver and export report dashboard
│   └── logs.html               # Persistent SQLite history audit logs
└── static/
    ├── css/
    │   └── style.css           # Custom variables (Dark Mode support), KPI grids
    └── js/
        └── theme.js            # Saves theme choice in localStorage, shows toasts
```

---

## 🚀 How to Run the Application

### 1. Prerequisites
Ensure you have Python 3.10+ installed on your system.

### 2. Install Dependencies
Run the following command to install the required libraries:
```bash
pip install -r requirements.txt
```

### 3. Run the Development Server
Start the Flask application:
```bash
python app.py
```

Open your browser and navigate to:
**[http://127.0.0.1:5000](http://127.0.0.1:5000)**

### 4. Running Verification Test Scripts
You can run the end-to-end data pipeline verification test script locally to inspect data transformations and output files:
```bash
python dataset/generate_mock_data.py
python -m unittest discover -s . (or run validation script)
```

A sample dirty dataset is pre-generated at:
`dataset/raw_customer_data.csv`
Use this file in the web app UI to test out the advanced cleaning features, dashboard widgets, and PDF downloads.
