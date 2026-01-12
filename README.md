# Customer Segmentation and Business Performance Analysis

## Overview

This project analyzes supermarket transaction data to understand customer
behavior and business performance. The primary focus is on comparing customer
segments and identifying differences in revenue contribution, purchasing
quantity, and spending patterns. The analysis is exploratory and aims to build
foundational data analysis skills using Python.

---

## Dataset

The dataset consists of supermarket sales transactions and includes variables
such as:

- Customer type (Member / Normal)
- Unit price
- Quantity purchased
- Sales
- Payment method
- Product line

The dataset is commonly used for beginner data analysis projects and is suitable
for learning exploratory data analysis and basic customer segmentation concepts.

---

## Objectives

- Compare revenue contribution between customer segments.
- Analyze purchasing behavior across customer types.
- Visualize business performance using basic plots.
- Practice structured exploratory data analysis (EDA).

---

## Methodology

The analysis follows a step-by-step exploratory approach:

- Data loading and inspection.
- Data cleaning and type checking.
- Summary statistics for key variables.
- Aggregation of sales by customer segment.
- Visualization using bar charts.
- Interpretation of results from a business perspective.

Only core Python data analysis libraries were used to keep the project simple and
transparent.

---

## Key Visualizations

- Total Revenue by Customer Segment
- Quantity Purchased by Customer Type
- Distribution of Sales Across Segments

Visualizations were created using Matplotlib to reinforce foundational plotting
skills.

---

## Key Findings

- Member customers contribute higher total revenue compared to normal customers.
- Members tend to purchase slightly higher quantities on average.
- Customer segmentation reveals meaningful differences in spending behavior.
- Simple exploratory analysis can already provide valuable business insights.

---

## Tools and Libraries Used

- Python
- pandas
- matplotlib

---

## How to run the project

1. Clone the repository:

```bash

git clone https://github.com/your-username/customer-segmentation-analysis.git
```

2. Navigate to the project directory:

```bash

cd customer-segmentation-analysis
```

3. Create and activate a virtual environment (optional but recommended):

```bash

python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

4. Install dependencies:

```bash

pip install -r requirements.txt
```

5. Open the Jupyter notebook:

```bash

jupyter notebook notebook/customer_segmentation_analysis.ipynb
```

---

## Project Structure

```
customer-segmentation-analysis/
│
├── data/
│   └── supermarket_sales.csv
├── notebook/
│   └── customer_segmentation_analysis.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Conclusion

This project demonstrated how basic customer segmentation and exploratory data
analysis can provide meaningful insights into business performance. By comparing
customer segments based on membership status, the analysis showed clear
differences in revenue contribution and spending behavior.

The findings indicate that member customers generate higher total revenue and
spend more per transaction on average than normal customers. These insights
highlight the potential value of loyalty programs and data-driven strategies
aimed at customer retention and conversion.

Overall, this project reinforced the importance of structured exploratory
analysis, clear visual communication, and business-focused interpretation. The
emphasis was on building strong analytical fundamentals rather than advanced
modeling, forming a solid foundation for more advanced analysis in future
projects.

## Author

Troy Sithole.
