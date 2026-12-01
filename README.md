# -plp-da-a4-student-eda-and-board-report
# PLP Data Analytics – Assignment 4
## Student Performance EDA and Duka Electronics Board Report

This repository contains two data analytics engagements completed using Python, Pandas, NumPy, Matplotlib and Seaborn.

## 1. Student Performance Analysis

The first engagement explores student performance across six counties in Kenya using a simulated dataset of 1,200 students.

### Key findings

1. **Performance distribution:** 56.00% of students were in the Meeting band, 35.75% were Exceeding, and 8.25% were At Risk.
2. **School-type difference:** Private school students had a mean score of 76.01, compared with 70.46 in public schools.
3. **Study hours:** The fitted trend showed an increase of approximately 2.12 marks for each additional study hour. The model had an R-squared of 0.495.
4. **Attendance:** Students with higher attendance generally had higher average scores.
5. **County variation:** Kisumu recorded the highest mean score (73.07), while Turkana recorded the lowest (70.97).

These are associations from simulated data and should not be interpreted as proof of cause and effect.

## 2. Duka Electronics Sales Analysis

The second engagement examines 1,000 sales orders recorded between January and June 2026.

The analysis explores revenue, products, branches, sales channels and monthly performance. It also presents a one-page visual report intended to support management discussions.

### Board report

![Duka Electronics Board Report](reports/duka_board_report.png)

## 3. How to Run the Analysis

### Requirements

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

### Run the notebooks

Open the notebooks in Jupyter Notebook or Google Colab:

- `student_eda.ipynb` – student performance exploratory data analysis.
- `board_report.ipynb` – Duka Electronics sales analysis and board report.

Run each notebook from beginning to end.

## 4. Repository Structure

```text
plp-da-a4-student-eda-and-board-report/
│
├── README.md
├── generate_data.py
├── requirements.txt
├── student_eda.ipynb
├── board_report.ipynb
├── dashboard.md
│
├── figures/
│   ├── channel_revenue.png
│   ├── before.png
│   ├── product_revenue.png
│   ├── branch_revenue.png
│   ├── monthly_revenue.png
│   ├── after.png
│   └── product_units_vs_revenue.png
│
└── reports/
    └── duka_board_report.png
```

## 5. Board Summary

The Duka Electronics analysis covers 1,000 orders and 3,012 units sold between January and June 2026, generating KES 71.79 million in revenue. Sales were concentrated in a small number of areas: laptops contributed 57.85% of revenue, while laptops and tablets together accounted for 84.80%. Nairobi was the strongest branch, contributing 36.36% of revenue. In-store purchases generated 57.07%, compared with 31.74% online and 11.20% through phone orders. Monthly revenue reached its highest point in April at KES 13.52 million, then fell to KES 10.90 million in June. Management should review the reasons for the decline, assess stock planning for high-value products, and examine performance differences across branches. Online sales also offer an opportunity for further review and improvement. These results describe the supplied dataset and do not establish why sales changed. The analysis can support discussion, but decisions should be checked against operational records and additional business context before major decisions.

---

**Note:** The datasets used in this assignment are simulated for learning and analysis purposes.
