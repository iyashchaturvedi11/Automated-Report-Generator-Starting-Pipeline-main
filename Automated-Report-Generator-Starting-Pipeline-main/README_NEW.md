# Automated Report Generator

An automated Python reporting pipeline that converts CSV sales data into a polished Word report and PowerPoint presentation.

The project demonstrates data processing with Pandas, chart generation with Matplotlib, and document automation with `python-docx` and `python-pptx`.

## Features

- Processes monthly sales data from a CSV file
- Calculates revenue, profit, growth, regional performance, and product performance metrics
- Generates five presentation-ready charts
- Creates a structured Word report
- Creates a six-slide PowerPoint presentation
- Supports PowerPoint-only or Word-only generation

## Generated Reports

| Output | Location |
|---|---|
| PowerPoint presentation | `output/Sales_Report.pptx` |
| Word report | `output/Sales_Report.docx` |

Intermediate chart images are stored in `charts/`.

## Requirements

- Python 3.10 or newer
- Pandas
- Matplotlib
- python-pptx
- python-docx
- openpyxl

## Installation

Clone or download the project, open a terminal in the project folder, and install the dependencies:

```bash
pip install -r requirements.txt
```

## Input Data

Place the sales data at:

```text
data/sales_data.csv
```

The CSV should contain the following columns:

| Column | Description |
|---|---|
| `Month` | Month abbreviation, such as `Jan` or `Feb` |
| `Region` | Sales region |
| `Product` | Product or service name |
| `Units_Sold` | Number of units sold |
| `Revenue` | Revenue value |
| `Target` | Revenue target |
| `Customer_Count` | Number of customers |
| `Returns` | Number of returns (optional) |
| `Expenses` | Associated expenses (optional) |

## Usage

Generate both reports:

```bash
python report_generator.py
```

Generate reports from a custom CSV:

```bash
python report_generator.py data/custom_sales.csv
```

Generate only the PowerPoint:

```bash
python report_generator.py --pptx-only
```

Generate only the Word document:

```bash
python report_generator.py --docx-only
```

## Project Structure

```text
.
├── report_generator.py   # Main pipeline entry point
├── config.py             # Branding and report configuration
├── data_processor.py     # CSV loading and KPI calculations
├── chart_builder.py      # Matplotlib chart generation
├── pptx_generator.py     # PowerPoint report generation
├── docx_generator.py     # Word report generation
├── data/
│   └── sales_data.csv
├── charts/
└── output/
```

## How It Works

1. `report_generator.py` loads the selected CSV file.
2. `data_processor.py` validates and processes the sales data.
3. `chart_builder.py` creates the chart images.
4. `pptx_generator.py` builds the presentation.
5. `docx_generator.py` builds the Word report.

## Customization

Update `config.py` to change:

- Company name
- Reporting period
- Brand colors
- KPI thresholds
- Output filenames
- Chart and document settings
