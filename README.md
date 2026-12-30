# HR Analytics Project | Employee Data Analysis & Attrition Prediction

## Project Overview

This project focuses on analyzing employee data to understand workforce characteristics, salary patterns, departmental differences, and employee attrition.

The project demonstrates an end-to-end HR analytics workflow using Python, statistical techniques, Power BI, and machine learning. It progresses from data cleaning and exploratory analysis to interactive dashboard development and employee attrition prediction.

The main objective is to transform HR data into meaningful insights and explore how predictive analytics can support employee retention planning.

## Project Objectives

- Clean and prepare the HR employee dataset.
- Identify missing values, duplicate records, and inconsistent data.
- Perform descriptive and inferential statistical analysis.
- Analyze employee demographics, salary, tenure, leave patterns, and performance ratings.
- Build an interactive HR dashboard using Power BI.
- Develop machine learning models to predict voluntary employee attrition.
- Compare model performance using classification evaluation metrics.
- Present findings and recommendations through reports and visualizations.

## Dataset Description

The project uses a synthetically generated HR employee dataset containing **1,000 employee records and 14 columns**.

The dataset includes:

- Employee_ID
- Name
- Age
- Gender
- City
- Education
- Department
- Job_Title
- Join_Date
- Years_at_Company
- Salary_INR
- Performance_Rating
- Leaves_Taken
- Employment_Status

The dataset contains employee demographic, employment, salary, performance, and leave-related information.

**Note:** Since the dataset is synthetic, the findings are illustrative and should not be treated as evidence about a real organization.

## Tools and Technologies

- **Python:** Data analysis and machine learning
- **Pandas:** Data cleaning and manipulation
- **NumPy:** Numerical operations
- **Matplotlib & Seaborn:** Data visualization
- **SciPy:** Statistical analysis
- **Scikit-learn:** Machine learning and model evaluation
- **Jupyter Notebook:** Interactive coding and analysis
- **Microsoft Power BI:** Interactive dashboard development
- **Microsoft Excel:** Data review and evaluation results
- **VS Code:** Development environment
- **Git & GitHub:** Version control and project documentation
- **Joblib:** Saving the trained model pipeline, where applicable

## Project Workflow

### Week 1: Data Cleaning and Preparation

- Imported the HR dataset using Pandas.
- Inspected dataset structure, columns, and data types.
- Identified missing values and duplicate records.
- Handled missing salary values using department-wise median values.
- Replaced missing performance ratings with "Not Rated".
- Validated the cleaned dataset and checked data consistency.

### Week 2: Statistical Analysis

Performed descriptive and inferential statistical analysis using Python.

**Descriptive analysis:**
- Calculated mean, median, mode, standard deviation, minimum, and maximum.
- Analyzed employee age, salary, tenure, and leave patterns.
- Created histograms, boxplots, countplots, and scatterplots.
- Examined salary distribution across departments.

**Inferential analysis:**
- Used Pearson correlation to examine the relationship between salary and years at the company.
- Applied one-way ANOVA to test differences in average salaries across departments.

**Key statistical findings:**
- Average employee age: 38.54 years.
- Average tenure: 4.90 years.
- Average salary: ₹72,086.60.
- Pearson correlation: r = 0.08949, p = 0.004625, indicating a statistically significant but very weak positive relationship.
- ANOVA: F = 145.283, p = 3.7 × 10⁻¹³², indicating that at least one department's mean salary differs.

### Week 3: Power BI Dashboard and Data Storytelling

Developed an interactive HR Analytics dashboard using Microsoft Power BI.

**Dashboard components:**
- Total Employees
- Average Salary
- Average Age
- Average Tenure
- Average Salary by Department
- Employee Age Distribution
- Salary versus Years at Company
- Average Leaves Taken by Department
- Performance Rating Distribution

**Interactive features:**
- Gender slicer
- Performance Rating slicer
- Department slicer

The dashboard helps explore workforce distribution, compensation, tenure, leave utilization, and performance patterns.

### Week 4: Predictive Analytics – Employee Attrition Prediction

Developed machine learning classification models to predict voluntary employee attrition.

**Target variable: Attrition**

- Active employees = 0
- Resigned employees = 1
- Terminated employees were excluded because the project focuses on voluntary resignation.

**Machine learning algorithms:**
- Logistic Regression
- Decision Tree Classifier

**Preprocessing and modelling workflow:**
- Prepared the target variable.
- Selected relevant employee features.
- Applied numerical and categorical preprocessing.
- Split the data into training and testing sets.
- Trained and evaluated classification models.
- Compared model performance using accuracy, precision, recall, F1-score, and ROC-AUC.
- Examined Decision Tree performance at different maximum-depth settings.

**Model Performance Comparison**

| Evaluation Metric | Logistic Regression | Decision Tree |
|---|---:|---:|
| Accuracy | 0.5305 | 0.6159 |
| Precision | 0.1884 | 0.2456 |
| Recall | 0.3824 | 0.4118 |
| F1-score | 0.2524 | 0.3077 |
| ROC-AUC | 0.4041 | 0.5219 |

**Key Findings:**
- Decision Tree performed better than Logistic Regression across all five evaluation metrics.
- Decision Tree achieved an accuracy of 61.59%.
- Decision Tree achieved the highest F1-score of 0.3077 among the two models.
- Maximum depth 5 achieved the highest F1-score among the tested Decision Tree depths.
- The low precision and ROC-AUC indicate that the current models have limited predictive ability.

The models are experimental and should not be used to make individual employee or employment decisions.

## Project Structure

```text
hr_data_analyst/
│
├── dashboard/
│   └── HR_Analytics_Dashboard.pbix
│
├── data/
│   ├── hr_cleaned_dataset.csv
│   └── hr_raw_dataset.csv
│
├── models/
│   └── attrition_model_pipeline.joblib
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── statistical_analysis.ipynb
│   └── predictive_analysis.ipynb
│
├── outputs/
|   │
|   ├── charts/
|   │   ├── age_distritbution.png
|   │   ├── correlation_heatmap.png
|   │   ├── department_distribution.png
|   │   ├── experience_vs_salary.png
|   │   └── salary_distribution.png
│   ├── attrition_distribution.png
│   ├── confusion_matrix_logistic.png
│   ├── confusion_matrix_tree.png
│   ├── model_comparison.png
│   ├── model_evaluation.xlsx
│   ├── roc_curve.png
│   └── statistical_summary.xlsx
│
├──.gitignore 
│
└── README.md
```


## How to Run the Project

1. Clone or download the repository.
2. Open the project folder in VS Code.
3. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn openpyxl joblib
```

4. Open the required Jupyter Notebook from the `notebooks` folder.
5. Run the notebook cells in sequence.
6. Open the Power BI `.pbix` file using Power BI Desktop to explore the dashboard.

## Project Deliverables

- Cleaned HR dataset.
- Data cleaning notebook.
- Statistical analysis notebook.
- Interactive Power BI dashboard.
- Predictive analytics notebook.
- Model evaluation workbook.
- Model comparison visualization.
- Predictive analytics report.
- Saved machine learning pipeline, if generated.

## Conclusion

This project demonstrates the application of data analytics and machine learning techniques to an HR dataset. It covers data cleaning, statistical analysis, dashboard development, and predictive modelling.

The project helped develop practical skills in Python, Pandas, statistical testing, data visualization, Power BI, and Scikit-learn. It also demonstrates how analytical findings can be communicated through reports and dashboards while recognizing the limitations and ethical considerations involved in HR data analysis.