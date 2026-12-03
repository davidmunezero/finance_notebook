# Finance Notebook

A Jupyter Notebook project that uses **pandas** and **Plotly** to explore and visualize financial transaction data.

## Overview

The notebook demonstrates common personal-finance analysis workflows, including:

- Summarizing income, expenses, and savings
- Examining monthly income trends
- Grouping transactions by category
- Comparing actual spending with category budgets
- Exploring the relationship between income and expenses
- Exporting category summaries to Excel

## Dataset

The project uses two CSV files in the `data/` directory:

- `data/transactions.csv` — transaction ID, date, type, amount, party, description, and category ID
- `data/categories.csv` — category ID, category name, and budget

The notebook contains 55 transaction records and 10 category records. The sample data spans September through November 2026.

## Notebook

Run the main analysis from:

```text
finance.ipynb
```

The notebook loads the CSV files, performs exploratory analysis, joins transaction and category data, creates visualizations, calculates budget discipline, and exports `category_summaries.xlsx`.

## Requirements

Install the Python packages used by the notebook:

```bash
pip install pandas plotly numpy openpyxl jupyter
```

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/davidmunezero/finance_notebook.git
cd finance_notebook
```

2. Install the required packages:

```bash
pip install pandas plotly numpy openpyxl jupyter
```

3. Start Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `finance.ipynb` and run the cells from top to bottom.

## Project Structure

```text
.
├── data/
│   ├── categories.csv
│   └── transactions.csv
├── finance.ipynb
├── LICENSE
└── README.md
```

## License

This project is licensed under the [MIT License](LICENSE).
