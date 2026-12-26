# Restaurant Sales & Customer Behavior Analytics

## Project Overview

An exploratory data analysis (EDA) project using Python to analyze restaurant sales, customer behavior, cuisine performance, payment preferences, and delivery operations. The project aims to support data-driven business decisions through descriptive analysis and visualization.

## Project Objectives

- Evaluate restaurant sales performance.
- Compare performance across cuisine categories.
- Analyze customer food and delivery ratings.
- Identify ordering patterns and peak order periods.
- Examine payment method preferences.
- Investigate delivery performance and low customer ratings.

## Key Analysis Areas

### 1. Restaurant Performance Analysis
- Customer ratings by restaurant.
- Total orders and sales amount by restaurant.
- Order amounts, sales quantities, and total items sold.
- Order time and payment method distribution.
- Delivery time analysis.

### 2. Cuisine Performance Analysis
- Restaurant distribution by cuisine.
- Sales performance and order volume by cuisine.
- Customer ratings and delivery time by cuisine.
- Payment method and order time distribution.

### 3. Customer Satisfaction Analysis
- Food and delivery rating distributions.
- Customer ratings by restaurant and cuisine.
- Ratings across order quantities and payment methods.

### 4. Sales & Order Analysis
- Total sales amount and order counts.
- Order amount and sales quantity analysis.
- Total items sold.
- Order time analysis.

### 5. Payment Method Analysis
- Payment method distribution.
- Payment preferences by restaurant and cuisine.
- Sales amount and customer ratings by payment method.

### 6. Delivery Performance Analysis
- Delivery time by restaurant and cuisine.
- Delivery time by order period and quantity.
- Delivery time by customer rating.
- Investigation of low delivery ratings (1, 2, and 3).

### 7. Cuisine Categories
- African Cuisine
- Arabian Cuisine
- Belgian Cuisine
- Chinese Cuisine
- Continental Cuisine
- French Cuisine
- North Indian Cuisine
- South Indian Cuisine

## Data Analysis Workflow

1. Import Python libraries.
2. Load restaurant and order datasets.
3. Select relevant features.
4. Merge datasets.
5. Perform exploratory data analysis.
6. Calculate and compare business metrics.
7. Create pivot tables and cross-tabulations.
8. Visualize analytical results.
9. Investigate customer satisfaction and delivery performance.

## Data Analysis Techniques

- Exploratory Data Analysis (EDA)
- Data Preparation and Feature Selection
- Data Merging and Aggregation
- GroupBy Analysis
- Pivot Tables
- Crosstabulation
- Data Reshaping (Melt)
- Descriptive Statistics
- Data Visualization

## Data Visualization

- Bar Charts
- Pie Charts
- Box Plots
- Histograms

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The analysis uses two datasets:

- `RestaurantOrders.xlsx`
- `RestaurantsDetails.xlsx`

Original dataset source: [Restaurant Sales Analysis](https://github.com/Ernest-30/Restaurant-Sales-Analysis)

## How to Run

1. Install Python and Jupyter Notebook.
2. Install the required libraries using `pip install pandas numpy matplotlib seaborn`.
3. Obtain the two Excel datasets and update the file paths in the notebook as needed.
4. Open `Restaurant Sales.ipynb` and run the cells in order.

## Business Applications

- Restaurant performance evaluation.
- Customer satisfaction improvement.
- Delivery operations optimization.
- Cuisine performance comparison.
- Payment experience improvement.
- Sales and order pattern identification.

# Usage
```bash
git clone https://github.com/Osama-Anmar/Analysis-Restaurant-Data.git
cd Analysis-Restaurant-Data
pip install -r requirements.txt
jupyter notebook "Restaurant Sales.ipynb"
```

