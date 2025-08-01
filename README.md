# Financial Modeling Automation: DCF to Tableau Dashboard
This project provides a powerful solution for financial analysts and business intelligence professionals by automating the transformation of a complex, multi-sheet Discounted Cash Flow (DCF) model from Excel into a clean, Tableau-ready dataset. The end goal is to enable dynamic, interactive visualization of financial projections and valuation metrics.

🎯 Project Objective
The core objective is to bridge the gap between traditional spreadsheet-based financial modeling and modern business intelligence. The project achieves this by:

Automating Data Cleaning & Structuring: A Python script processes a standard DCF model, which is typically difficult to use in BI tools.

Transforming Data for Visualization: It converts the wide, time-series data (where years are columns) into a long, "tidy" format that is optimal for Tableau.

Enabling Interactive Dashboards: The final output powers a Tableau workbook with dynamic charts for analyzing revenue drivers, cost structures, financial health, and company valuation.

⚙️ Workflow
The project follows a simple but effective three-step process:

Input: A detailed, multi-sheet DCF model created in Microsoft Excel (DCF_Tableau.xlsx). This includes sheets for assumptions, financial statements (IS, BS, CFS), various schedules, and valuation.

Processing: The main.ipynb Jupyter Notebook runs a Python script that uses the Pandas library to:

Read each sheet from the input Excel file.

Unpivot (or "melt") the data, turning yearly columns into rows.

Assign categories (e.g., 'Income Statement', 'Revenue Drivers') to each metric.

Combine all the processed data into a single, clean master table.

Output & Visualization:

The script generates a new Excel file, Tableau_Ready_DCF.xlsx, containing the consolidated data.

This output file is then used as the data source for the Book1.twb Tableau workbook, which features several interactive dashboards.

✨ Key Features & Visualizations
The resulting Tableau dashboard (Book1.twb) includes several views to analyze the company's financial performance and valuation:

Financial Overview: A high-level look at key metrics like Revenue, EBIT, and PAT over time.

Revenue Analysis: A breakdown of revenue drivers, such as sales volume and price, with year-over-year growth calculations.

Cost Breakdown: Visualizations of the major cost components as a percentage of revenue and their trends.

Balance Sheet Analysis: A waterfall chart or similar view to understand the structure of assets and liabilities.

Valuation Summary: Key outputs from the DCF model, such as Enterprise Value and Equity Value per Share.

🛠️ Tech Stack
Data Processing: Python, Pandas, Openpyxl

Development Environment: Jupyter Notebook

Data Visualization: Tableau

📁 File Structure
.
├── DCF_Tableau.xlsx                # Input: The original, complex Excel financial model.
├── main.ipynb                      # The core Python script for data processing.
├── Tableau_Ready_DCF.xlsx          # Output: The cleaned and structured data for Tableau.
└── Book1.twb                       # The final Tableau workbook with all the dashboards.

🚀 How to Use
Prerequisites: Ensure you have Python installed, along with the pandas and openpyxl libraries.

pip install pandas openpyxl

Prepare Your Data: Place your own multi-sheet DCF model in the root directory and name it DCF_Tableau.xlsx, or update the input_file variable in the script.

Run the Script: Open main.ipynb in a Jupyter environment and run all the cells.

View the Output: The script will generate the Tableau_Ready_DCF.xlsx file.

Connect to Tableau: Open Book1.twb in Tableau. If needed, redirect the data source to the newly generated Tableau_Ready_DCF.xlsx file to see your own data visualized.

许可 (License)
This project is licensed under the MIT License.