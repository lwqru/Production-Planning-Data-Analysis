# Production Planning Data Analysis

This project demonstrates a complete production planning data analysis workflow using Python.

The dataset used in this project is **synthetic** and was created for learning and portfolio purposes to simulate a real production planning environment.

---

## Project Information

| Item | Details |
|------|---------|
| Project Title | Production Planning Data Analysis |
| Industry | Manufacturing |
| Dataset | Synthetic Production Planning Data |
| Tools | Python, Pandas, NumPy, Matplotlib, Google Colab, Excel |

---

## Project Objectives

The objectives of this project were:

- Load and inspect the production planning dataset.
- Clean and prepare the data for analysis.
- Handle missing values and duplicate records.
- Create additional features to improve analysis.
- Perform Exploratory Data Analysis (EDA).
- Calculate Key Performance Indicators (KPIs).
- Visualize production planning data.
- Generate business insights and recommendations.

---

## Dataset Description

The dataset contains production planning information including:

- Order ID
- Customer
- Product
- Category
- Order Quantity
- Planned Quantity
- Production Date
- Production Line
- Shift
- Warehouse
- Production Status
- Priority

The dataset was imported into Python using Pandas for further analysis.

### Dataset Preview

![Dataset Sample](images/dataset_sample.png)

*A sample of the production planning dataset after being loaded into Python.*

---

## Data Cleaning

The following preprocessing steps were completed before analysis:

- Checked missing values.
- Checked duplicate records.
- Converted date columns into datetime format.
- Filled missing values where appropriate.
- Created new calculated columns.
- Prepared the dataset for analysis.

### Missing Values

![Missing Values](images/missing_values.png)

*The dataset was checked for missing values before the cleaning process.*

---

## Exploratory Data Analysis (EDA)

### Product Analysis

![Product Analysis](images/product_analysis.png)

*This chart presents the total production quantity for each product and helps identify the highest-demand products.*

---

### Customer Analysis

![Customer Analysis](images/customer_analysis.png)

*This chart compares customer order quantities to identify the customers with the highest production demand.*

---

### Order Status Distribution

![Order Status](images/order_status.png)

*This chart illustrates the distribution of production order status, including completed, planned, in-progress, and delayed orders.*

---

### Production Line Analysis

![Production Line](images/production_line.png)

*This chart compares production quantities across different production lines.*

---

### Shift Analysis

![Shift Analysis](images/shift_analysis.png)

*This chart presents production quantities across work shifts.*

---

### Monthly Production Analysis

![Monthly Production](images/monthly_production.png)

*This chart illustrates monthly production trends.*

---

## Key Performance Indicators (KPIs)

The following KPIs were calculated during the analysis:

- Total Orders
- Total Production Quantity
- Average Order Quantity
- Completed Orders
- Delayed Orders

These KPIs provide an overall overview of production planning performance.

---

## Key Findings

The analysis resulted in several important observations:

- Identified the products with the highest production demand.
- Analyzed customer ordering behavior.
- Compared production quantities across production lines.
- Evaluated production performance across work shifts.
- Identified monthly production trends.
- Measured completed and delayed production orders.

---

## Recommendations

Based on the analysis, the following recommendations are suggested:

- Increase production capacity for high-demand products.
- Monitor delayed production orders regularly.
- Improve production scheduling.
- Optimize production line utilization.
- Continue using data analysis techniques to support production planning decisions.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- Microsoft Excel

---

## Project Structure

```text
Production-Planning-Data-Analysis/
│
├── Production_Planning.ipynb
├── Cleaned_Production_Data.xlsx
├── README.md
└── images/
    ├── dataset_sample.png
    ├── missing_values.png
    ├── product_analysis.png
    ├── customer_analysis.png
    ├── order_status.png
    ├── production_line.png
    ├── shift_analysis.png
    └── monthly_production.png
```

---

## Note

**The dataset used in this project is synthetic and was created solely for learning and portfolio purposes. It does not represent any real company data.**
