# Expectation Decider

### Mathematics & Advanced Statistics \| Student Performance Probability Analysis

> **Project role:** Junior Data Analyst\
> **Dataset:** 200 synthetic student records\
> **Tools:** Python, Jupyter Notebook, Pandas, NumPy and Matplotlib

------------------------------------------------------------------------

## Table of Contents

1.  [Project Overview](#project-overview)
2.  [Problem Statement](#problem-statement)
3.  [Project Objectives](#project-objectives)
4.  [Dataset Description](#dataset-description)
5.  [Tools and Technologies](#tools-and-technologies)
6.  [Project Workflow](#project-workflow)
7.  [Statistical Analysis Performed](#statistical-analysis-performed)
    -   [1. Import Libraries](#1-import-the-required-libraries)
    -   [2. Generate the Dataset](#2-generate-the-synthetic-dataset)
    -   [3. Data Quality Checks](#3-data-quality-checks)
    -   [4. Basic
        Probability](#4-understanding-probability--empirical-calculations)
    -   [5. Empirical and Theoretical
        Probability](#5-empirical-probability-and-theoretical-probability)
    -   [6. Random Variable and Probability
        Distribution](#6-random-variable-and-binomial-probability-distribution)
    -   [7. Venn Diagram](#7-venn-diagram--study-hours-and-attendance)
    -   [8. Contingency Table and Probability
        Calculations](#8-contingency-table-and-probability-calculations)
    -   [9. Relationship Between
        Events](#9-understanding-relationships-between-events)
    -   [10. Bayes' Theorem](#10-bayes-theorem-application)
    -   [11. Exploratory Analysis](#11-additional-exploratory-analysis)
    -   [12. Final Summary](#12-final-summary-and-business-insights)
8.  [Key Findings](#key-findings)
9.  [Business Insights](#business-insights)
10. [Limitations](#limitations)
11. [Project Files](#project-files)
12. [How to Run the Notebook](#how-to-run-the-notebook)
13. [Conclusion](#conclusion)

------------------------------------------------------------------------

## Project Overview

**Expectation Decider** is a probability and statistical analysis
project based on student academic information. The project explores how
study hours, attendance, participation in group discussions and previous
test scores relate to final examination outcomes.

Working from the perspective of a junior data analyst, this project uses
Python to generate and inspect a student dataset, calculate
probabilities, create statistical tables and visualisations, and
interpret the results.

The purpose is to demonstrate the use of Mathematics and Advanced
Statistics in a practical data-analysis scenario.

## Problem Statement

An educational research institute wants to understand student
performance patterns before developing an expectation model for a
competitive mathematics examination.

A sample of 200 student records is used for this exercise. The analysis
focuses on the following information:

-   Weekly study hours
-   Lecture attendance percentage
-   Participation in group discussions
-   Previous internal test score
-   Final examination result (Pass/Fail)

The project applies probability concepts and statistical techniques to
explore these variables and identify patterns in the data.

## Project Objectives

-   Generate a dataset containing 200 student records.
-   Inspect the dataset for missing values, duplicate records and
    invalid values.
-   Calculate empirical and theoretical probabilities.
-   Construct a random variable and binomial probability distribution.
-   Calculate the mean and variance of the distribution.
-   Visualise the overlap between study hours and attendance using a
    Venn diagram.
-   Analyse group discussion participation against final examination
    results using a contingency table.
-   Calculate joint, marginal and conditional probabilities.
-   Determine whether selected events are independent, dependent or
    mutually exclusive.
-   Apply Bayes' Theorem using the historical percentages supplied in
    the assignment.
-   Present findings and limitations in a clear analytical report.

## Dataset Description

The notebook generates a **synthetic dataset of 200 students**.
Synthetic means the records are artificially created for learning and
demonstration; they do not represent real students.

  -----------------------------------------------------------------------
  Column                  Description             Data type
  ----------------------- ----------------------- -----------------------
  `student_id`            Unique identifier       Text
                          assigned to each        
                          student                 

  `study_hours`           Number of hours studied Numeric
                          per week                

  `attendance`            Percentage of lecture   Numeric
                          attendance              

  `group_discussion`      Whether the student     Categorical
                          participates in group   
                          discussions (Yes/No)    

  `previous_test_score`   Marks obtained in the   Numeric
                          previous internal test, 
                          out of 100              

  `final_exam_pass`       Final examination       Categorical
                          result (Pass/Fail)      
  -----------------------------------------------------------------------

### Dataset summary used in the probability exercises

  Measure                                                Count
  ---------------------------------------------------- -------
  Total students                                           200
  Passed                                                   140
  Failed                                                    60
  Participated in group discussions                        100
  Studied more than 10 hours/week                           90
  Attendance above 80%                                     120
  Both study hours above 10 and attendance above 80%        60

The group-discussion and final-result counts are:

  Group discussion        Pass     Fail     Total
  ------------------ --------- -------- ---------
  Yes                       80       20       100
  No                        60       40       100
  **Total**            **140**   **60**   **200**

## Tools and Technologies

  Tool / Library            Purpose
  ------------------------- -------------------------------------------------------
  Python                    Main programming language
  Jupyter Notebook          Writing and running code with explanations
  Pandas                    Dataset creation, inspection and analysis
  NumPy                     Numerical operations and reproducible data generation
  Matplotlib                Charts and visualisations
  Google Colab (optional)   Running the notebook in a browser
  GitHub                    Project version control and submission

## Project Workflow

1.  Import the required Python libraries.
2.  Generate the 200-record synthetic dataset.
3.  Check data quality and inspect descriptive statistics.
4.  Calculate basic empirical probabilities.
5.  Compare empirical probability with a theoretical binomial
    calculation.
6.  Construct the probability distribution for the number of passes
    among three selected students.
7.  Calculate the distribution's mean and variance.
8.  Create a Venn diagram for study hours and attendance.
9.  Create a contingency table for group discussion and final result.
10. Calculate joint, marginal and conditional probabilities.
11. Test event relationships.
12. Apply Bayes' Theorem to the separate historical information in the
    assignment.
13. Perform additional exploratory analysis and summarise findings.

## Statistical Analysis Performed

The complete code, outputs, tables and charts are available in the
[Practical Jupyter Notebook](Expectation_Decider_Practical.ipynb).

### 1. Import the Required Libraries

The project imports Pandas, NumPy and Matplotlib. These libraries
support data handling, numerical calculations and visualisation.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#1-import-the-required-libraries)

### 2. Generate the Synthetic Dataset

A reproducible dataset of 200 student records is generated. A fixed
random seed is used so that the generated numeric values can be
reproduced when the notebook is run again.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#2-generate-the-synthetic-dataset)

### 3. Data Quality Checks

The dataset is checked for:

-   Missing values
-   Duplicate rows
-   Non-negative study hours
-   Attendance values between 0 and 100
-   Previous test scores between 0 and 100

Descriptive statistics are also produced for the numeric columns.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#3-data-quality-checks)

### 4. Understanding Probability --- Empirical Calculations

Empirical probability is calculated from observed counts in the
generated dataset.

For example:

\[ P(`\text{Pass}`{=tex})=`\frac{140}{200}`{=tex}=0.70=70% \]

The notebook also calculates the probability of failing, participating
in group discussions, and participating in group discussions while
passing.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#4-understanding-probability--empirical-calculations)

### 5. Empirical Probability and Theoretical Probability

The empirical probability of passing is calculated from the dataset.

For the theoretical example, a binomial model is used to calculate the
probability that exactly two out of three independently selected
students pass, assuming a pass probability of 0.70.

\[ P(X=2)=`\binom{3}{2}`{=tex}(0.7)\^2(0.3)=0.441=44.1% \]

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#5-empirical-probability-and-theoretical-probability)

### 6. Random Variable and Binomial Probability Distribution

The random variable is defined as:

\[ X=`\text{Number of students passing out of 3}`{=tex} \]

Possible values are 0, 1, 2 and 3. The notebook constructs the binomial
probability distribution and displays it in a table and bar chart.

-   **Mean:** 2.1
-   **Variance:** 0.63

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#6-random-variable-and-binomial-probability-distribution)

### 7. Venn Diagram --- Study Hours and Attendance

Two events are compared:

-   **Event A:** Study hours greater than 10 per week.
-   **Event B:** Attendance greater than 80%.

The generated dataset contains 90 students in Event A, 120 in Event B
and 60 in their overlap.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#7-venn-diagram--study-hours-and-attendance)

### 8. Contingency Table and Probability Calculations

A contingency table compares group discussion participation with final
examination results.

The notebook calculates:

-   **Joint probability:** (P(G`\cap `{=tex}P)=80/200=0.40=40%)
-   **Marginal probability:** (P(P)=140/200=0.70=70%)
-   **Conditional probability:** (P(P`\mid `{=tex}G)=80/100=0.80=80%)

Here, G represents group discussion participation and P represents
passing.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#8-contingency-table-and-probability-calculations)

### 9. Understanding Relationships Between Events

The project checks whether group discussion participation and passing
are independent, dependent or mutually exclusive.

-   (P(G`\cap `{=tex}P)=0.40)
-   (P(G)`\times `{=tex}P(P)=0.50`\times0.70`{=tex}=0.35)

Since these values are not equal, the events are not independent. Since
their joint probability is not zero, they are not mutually exclusive.
They are therefore dependent in this illustrative dataset.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#9-understanding-relationships-between-events)

### 10. Bayes' Theorem Application

Bayes' Theorem is applied using the historical percentages provided in
the assignment:

-   (P(H`\mid `{=tex}P)=0.70)
-   (P(H`\mid `{=tex}F)=0.40)
-   (P(H)=0.60)

The overall pass probability is first derived using the law of total
probability. Bayes' Theorem then gives:

\[ P(P`\mid `{=tex}H)=0.7778`\approx77.78`{=tex}% \]

**Important:** These supplied historical percentages are separate from
the synthetic dataset's 70% pass rate. The notebook keeps this
calculation separate rather than mixing the two sets of assumptions.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#10-bayes-theorem-application)

### 11. Additional Exploratory Analysis

The notebook compares average study hours, attendance and previous test
scores between the Pass and Fail groups. It also visualises average
previous test scores by final examination result.

These are descriptive comparisons and should not be interpreted as proof
of causation.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#11-additional-exploratory-analysis)

### 12. Final Summary and Business Insights

The final notebook section brings together the main statistical
findings, interpretations and limitations.

[Open this section in the
notebook](Expectation_Decider_Practical.ipynb#12-final-summary-and-business-insights)

## Key Findings

  Analysis                                                    Result
  --------------------------------------------------------- --------
  Empirical probability of passing                               70%
  Theoretical probability of exactly 2 passes out of 3         44.1%
  Mean of the binomial distribution                              2.1
  Variance of the binomial distribution                         0.63
  Students meeting both Venn diagram conditions                   60
  Joint probability: discussion and pass                         40%
  Marginal probability: pass                                     70%
  Conditional probability: pass given discussion                 80%
  Bayes' Theorem result using supplied historical figures     77.78%

## Business Insights

1.  The generated dataset has an overall pass rate of 70%.
2.  The observed pass rate among students participating in group
    discussions is 80%, compared with the overall pass rate of 70%.
3.  Sixty students meet both the study-hours and attendance conditions
    used in the Venn diagram.
4.  The supplied historical attendance figures produce a 77.78%
    probability of passing given high attendance.
5.  Study hours, attendance, group discussion participation and previous
    test scores are useful variables to explore when studying student
    performance.

These findings describe patterns in the illustrative data. They do not
establish that any one factor causes a student to pass.

## Limitations

-   The dataset is synthetic and is intended for academic demonstration
    only.
-   The binomial example assumes independent selections and a constant
    probability of passing.
-   The Bayes' Theorem calculation uses separate historical percentages
    supplied in the assignment.
-   Observed association does not establish causation.
-   The project is a statistical analysis exercise, not a validated
    production-ready prediction system.
-   A real student-performance model would require representative
    real-world data, appropriate privacy safeguards, model evaluation
    and independent validation.

## Project Files

  ----------------------------------------------------------------------------------------------------------------
  File                                                                         Description
  ---------------------------------------------------------------------------- -----------------------------------
  [Expectation_Decider_Practical.ipynb](Expectation_Decider_Practical.ipynb)   Complete practical notebook
                                                                               containing code, explanations,
                                                                               calculations, tables and charts

  [expectation_decider_dataset.csv](expectation_decider_dataset.csv)           Synthetic dataset containing 200
                                                                               student records

  `README.md`                                                                  Project documentation and
                                                                               navigation
  ----------------------------------------------------------------------------------------------------------------

### Additional submission items

Add these when they are ready:

-   **Theory PDF:** Add your completed notebook pages as a PDF and link
    the file here.
-   **Video explanation:** Upload the 5--10 minute recording to Google
    Drive or YouTube (Unlisted), then replace the placeholder below with
    the actual share link.

`[Add your video explanation link here]`

## How to Run the Notebook

### Option 1: Google Colab

1.  Download the [practical
    notebook](Expectation_Decider_Practical.ipynb).
2.  Open [Google Colab](https://colab.research.google.com/).
3.  Select **File → Upload notebook**.
4.  Upload the downloaded `.ipynb` file.
5.  Run the notebook cells from top to bottom.

The notebook generates its own synthetic dataset, so the CSV file is
also provided as a separate project deliverable.

### Option 2: Jupyter Notebook

1.  Install Python and Jupyter Notebook.
2.  Install the required libraries:

``` bash
pip install pandas numpy matplotlib
```

3.  Open the project folder in your terminal.
4.  Start Jupyter Notebook:

``` bash
jupyter notebook
```

5.  Open `Expectation_Decider_Practical.ipynb` and run the cells in
    order.

## Conclusion

The Expectation Decider project demonstrates how a junior data analyst
can use Python and statistical methods to explore student performance
data. It covers data generation, data quality checks, probability
calculations, probability distributions, visualisation, contingency
analysis and Bayes' Theorem.

The project connects statistical concepts with a practical educational
research scenario and presents the results through code, tables, charts
and written interpretations.

------------------------------------------------------------------------

**Project:** Expectation Decider\
**Subject:** Mathematics & Advanced Statistics\
**Role:** Junior Data Analyst
