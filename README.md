# Student Performance Factors Analysis

## 📌 Project Overview

This project focuses on analyzing student performance using various factors such as study hours, attendance, parental involvement, access to resources, motivation, and other educational and lifestyle factors.

The main goal is to understand how these factors are associated with students' academic performance and identify meaningful insights that can support better educational decisions.

## 🎯 Project Objectives

- Analyze the factors influencing student academic performance.
- Understand the relationship between study hours and exam scores.
- Explore the impact of attendance on academic performance.
- Analyze parental involvement and motivation levels.
- Identify patterns and trends in student performance.
- Generate meaningful insights and recommendations.

## 📂 Dataset Information

**Dataset Name:** Student Performance Factors

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/lainguyn123/student-performance-factors

The dataset contains information about students' academic, personal, and environmental factors.

### Key Features

| Column Name | Description |
|---|---|
| Hours_Studied | Hours spent studying per week |
| Attendance | Percentage of classes attended |
| Parental_Involvement | Level of parental involvement |
| Access_to_Resources | Availability of educational resources |
| Extracurricular_Activities | Participation in extracurricular activities |
| Sleep_Hours | Average sleeping hours |
| Previous_Scores | Previous examination scores |
| Motivation_Level | Student motivation level |
| Internet_Access | Availability of internet access |
| Tutoring_Sessions | Number of tutoring sessions |
| Family_Income | Family income category |
| Teacher_Quality | Quality of teaching |
| School_Type | Type of school |
| Peer_Influence | Influence of peers |
| Physical_Activity | Level of physical activity |
| Learning_Disabilities | Learning disability information |
| Parental_Education_Level | Parents' education level |
| Distance_from_Home | Distance from home to school |

## 🛠️ Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 🔍 Data Cleaning and Preprocessing

The following data cleaning activities have been performed:

1. **Data Loading:** Imported the dataset into Jupyter Notebook using Pandas.
2. **Data Inspection:** Examined dataset structure, dimensions, and column information.
3. **Missing Value Analysis:** Identified and handled missing values.
4. **Duplicate Checking:** Checked for duplicate records.
5. **Data Type Checking:** Verified the data types of columns.
6. **Categorical Inconsistency Checking:** Checked categorical columns for inconsistent values.
7. **Outlier Detection:** Identified outliers using boxplots and the IQR method.
8. **Invalid Value Correction:** Examined exam scores exceeding the maximum possible score and corrected values above 100 to 100.
9. **Cleaned Dataset Export:** Exported the cleaned dataset into CSV format.


##  Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset, examine distributions, identify relationships, and discover patterns.

### Objectives of EDA
* Understand the distribution of student performance.
* Identify factors affecting students' exam scores.
* Analyse relationships between numerical variables.
* Compare exam performance across different categories.
* Identify patterns, trends and correlations.

A. Univariate Analysis
Univariate analysis was performed to study individual variables.

B. Bivariate Analysis
Bivariate analysis was performed to understand the relationship between two variables.

C. Multivariate Analysis
Multivariate analysis was performed to examine the relationship between multiple variables simultaneously.


1. Academic Factors

- Hours Studied

- Previous Scores

- Tutoring Sessions

- Parental Involvement

- Motivation Level

2. Family Background Factors

- Family Income

- Parental Education Level

- Parental Involvement

3. Physical and Lifestyle Factors

- Sleep Hours

- Physical Activity

- Attendance

4. School Environment Factors

- Teacher Quality

- School Type

- Access to Resources

- Internet Access

5. Personal and Social Factors

- Gender

- Peer Influence

- Extracurricular Activities

- Learning Disabilities

## Visualization

- Distribution of Exam Scores - Histogram - Seaborn

- Peer Influence Among Students - Countplot - Seaborn

- Gender Distribution - Pie Chart - Matplotlib

- Resource Accessing Among Students - Histogram - Plotly

- Study Hours Vs Exam Score - Regression Plot - Seaborn

- Tutoring Sessions Vs Exam Score - Bar plot - Seaborn

- Average Exam Score by Family_Income - Bar plot - Seaborn

- Average Exam Score by Distance From Home - Bar plot - Seaborn

- Average Exam Score by Parental Involvement - Bar plot - Seaborn

- Correlation Heat Map of Numerical Columns - Heat map - Seaborn

- Teacher Quality vs School Type vs Average Exam Score - Grouped Bar chart -Seaborn

- Parental Involvement × Motivation Level vs Exam Score - Grouped Bar Chart - Seaborn

- Previous Scores × Motivation Level vs Exam Score - Multi-Line Plot - Plotly

## Key Insights

- Attendance and study hours have a positive relationship with exam scores.

- Students with higher parental involvement show slightly better performance.

- Teacher quality shows some variation in student scores.

- Students with positive peer influence have slightly higher average scores.

- Public and private school students have similar average exam scores.

- Lifestyle factors show relatively small differences in exam performance.

## Recommendations

- Encourage regular class attendance.

- Develop good study habits among students.

- Increase parental involvement in education.

- Provide additional support to students who need it.

- Improve teaching methods and learning facilities.

- Encourage positive peer relationships and healthy lifestyles.

## Conclusion

This project helped identify different factors related to student academic performance. Attendance and study hours show stronger relationships with exam scores compared to several other factors. The analysis highlights the importance of understanding students' academic and personal backgrounds to support better learning outcomes.


## 📁 Project Structure

```text
Student-Performance-Analysis/
│
├── Dataset/
│   ├── student_performance_factors.csv
│   └── student_performance_cleaned.csv
│
├── Notebook/
│   └── Student_Performance_Analysis.ipynb
│
└── README.md
```

## 👩‍💻 Author

**Sunaina K Sulaiman**

Aspiring Data Analyst

Skills: Python | Excel | SQL | Power BI

