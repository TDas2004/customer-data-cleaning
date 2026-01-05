# Customer Data Cleaning Project (Python & Pandas)

## Objective
The goal of this project is to clean raw customer call data and **filter out non-paying customers**, producing a business-ready dataset for further analysis.

## Dataset Description
- **Raw data:** Customer call list containing missing values, inconsistent text, and unwanted records.
- **Cleaned data:** Filtered dataset containing only relevant (paying) customers.

## Data Cleaning Tasks Performed
- Removed missing and invalid values (NaN, blanks, N/A, None)
- Trimmed extra spaces from text columns
- Standardized text formatting
- Removed duplicate and unwanted records
- Filtered out **non-paying customers**
- Reset and corrected index after row removal
- Exported final cleaned data to Excel

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook
- Excel (final output)

## Project Structure

Customer-Data-Cleaning/
│── data/
│ ├── Raw data.xlsx
│ └── cleaned_data.xlsx
│── cleaned_data.ipynb
│── requirements.txt
│── README.md


## How to Run the Project
1. Install required libraries:
```bash
pip install -r requirements.txt

## Open the notebook:

jupyter notebook cleaned_data.ipynb

# Run all cells to generate the cleaned Excel file.


## Output
- **cleaned_data.xlsx** — Final filtered dataset containing only paying customers.


## Key Learning Outcomes
- Real-world data cleaning using Pandas
- Handling missing and inconsistent data
- Business-driven data filtering
- Exporting clean data for reporting and analysis
