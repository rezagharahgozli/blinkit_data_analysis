# Blinkit Sales Data Analysis

This project focuses on **exploratory data analysis (EDA)** of Blinkit sales data using **Python**, **Pandas**, **Matplotlib**, and **Seaborn**.  
The goal is to clean the dataset, calculate key business metrics, and visualize sales performance across different product and outlet categories.

## Project Overview

In this notebook, I performed:

- Data loading and inspection
- Basic data cleaning
- Standardization of inconsistent category values
- Calculation of important business metrics
- Sales analysis by product type, fat content, outlet size, location, and establishment year
- Data visualization using charts

## Dataset

The dataset used in this project is:

- `blinkit_data.csv`

It contains sales-related information such as:

- Item Fat Content
- Item Type
- Sales
- Rating
- Outlet Size
- Outlet Location Type
- Outlet Establishment Year

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Key Analysis Performed

### Data Inspection
- Previewed the dataset using `head()` and `tail()`
- Checked dataset shape
- Reviewed columns and data types

### Data Cleaning
- Cleaned inconsistent values in `Item Fat Content`
- Replaced:
  - `LF` → `Low Fat`
  - `low fat` → `Low Fat`
  - `reg` → `Regular`

### Business Metrics
The notebook calculates:

- **Total Sales**
- **Average Sales**
- **Number of Items Sold**
- **Average Rating**

### Visualizations
The project includes visual analysis for:

- Total sales by fat content
- Total sales by item type
- Fat content sales by outlet location
- Total sales by outlet establishment year
- Sales by outlet size
- Sales by outlet location type

## Sample Insights

Some business questions explored in this project include:

- Which fat content category generates more sales?
- Which item types perform best?
- How does outlet location affect sales?
- Which outlet sizes contribute most to revenue?
- How do sales vary by establishment year?

## Project Structure

```bash
Blinkit/
│
├── Blinkit.ipynb
├── blinkit_data.csv
└── README.md
How to Run

Clone this repository:

git clone https://github.com/your-username/your-repository-name.git

Open the project folder:

cd your-repository-name

Install dependencies:

pip install pandas numpy matplotlib seaborn

Run the notebook:

jupyter notebook
Future Improvements

Handle missing values and duplicates more thoroughly

Perform deeper statistical analysis

Add feature engineering

Build an interactive dashboard with Power BI or Streamlit

Apply machine learning models for sales prediction

Author

Mohammadreza Gharahgozlee
GitHub: rezagharahgozli