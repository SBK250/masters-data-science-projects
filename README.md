# Master's Data Science & Business Analytics Projects

A collection of academic projects completed during my M.Sc. in Applied Data Science & Artificial Intelligence (Business Analytics) at SRH University, Germany. The focus is applying data preparation, statistical thinking and visualization to practical business questions.

## Project index

| Project | Business question | Notebook / artifact |
| --- | --- | --- |
| Customer Churn Analysis | How do customer contract types and monthly charges relate to churn? | [Jupyter notebook](Kancherla_Sai_Baba_python_project.ipynb) |
| CMS Hospital Performance Audit | How do Medicare spending scores relate to selected hospital quality measures? | [Jupyter notebook](Saibaba_Kancherla_FSDS_Project.ipynb) |
| Statistics Assignment | Academic statistics coursework | [Assignment archive](Sai%20Baba%20Kancherla%20statastics%20assignment.zip) |

## 1. Telecom customer churn analysis

Exploratory analysis of the [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

**Dataset and workflow**
- 7,043 customer records, 21 original columns.
- Converted total charges from text to numeric and excluded 11 records with missing total charges.
- Used customer segmentation, grouped comparisons and charts to explore contract type, charges and churn status.

**Recorded observations:** 1,869 customers had churned in the original dataset (26.5%). Mean monthly charges were higher among churned customers within each contract category in the notebook's grouped comparison. These descriptive findings can guide further investigation of customer retention; they do not establish causality or statistical significance.

**Tools:** Python, Pandas, NumPy, Matplotlib, Jupyter.

## 2. CMS national hospital performance audit

Exploratory analysis of [CMS hospital provider datasets](https://data.cms.gov/provider-data/topics/hospitals), combining hospital information, Medicare spending and selected clinical quality measures.

**Dataset and workflow**
- Automated download and extraction of CMS data.
- Combined three datasets using Facility ID, retaining 5,432 hospital records in the recorded run.
- Converted unavailable values to missing data, standardized numeric columns and investigated spending-score outliers.
- Visualized spending and clinical measure distributions and compared selected hospital characteristics.

**Limitations:** Many hospitals have missing spending or clinical scores. The measure definitions, missing-data handling and exploratory ratio should be validated before using results for hospital performance comparisons. This is a coursework analysis, not a validated clinical or policy decision system.

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Requests, Jupyter.

## Reproducing the notebooks

Install the main Python dependencies in a virtual environment:

```bash
python -m pip install pandas numpy matplotlib seaborn requests jupyter
jupyter notebook
```

- Download the Telco CSV separately from the dataset source and place it next to the churn notebook using the filename expected in the notebook: `WA_Fn-UseC_-Telco-Customer-Churn.csv`.
- The CMS notebook downloads the current release from CMS. Because the source is updated, the number of records and results may differ from the saved outputs.
- Open the notebooks and execute cells from top to bottom. The original outputs are retained as a record of the coursework; the notebooks have not been independently rerun for this README.

## About

Sai Baba Kancherla | Data Analytics & Business Intelligence | [Portfolio](https://sbk250.github.io/)
