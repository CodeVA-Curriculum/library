# Lesson 3.1: Visual Vocabulary & Chart Interpretation Guide

**Name:** __________________________________________ &nbsp;&nbsp;&nbsp;&nbsp; **Date:** ________________

Use this reference sheet while designing your screen time survey, building your data table, and writing Python code in `pandas`.

---

## Part 1: Data Representation Vocabulary

### 1. Table (DataFrame)
A **table** (called a **DataFrame** in Python) organizes data into rows and columns.
* **Case (Row $\rightarrow$):** One person or respondent in your survey.
* **Attribute (Column $\downarrow$):** One question or measurement recorded for every person.

| `respondent_id` *(Case)* | `daily_screen_hours` *(Attribute 1)* | `top_category` *(Attribute 2)* | `phone_before_bed` *(Attribute 3)* |
| :---: | :---: | :--- | :---: |
| **1** | `4.5` | `Social Media` | `Yes` |
| **2** | `6.0` | `Video/Streaming` | `Yes` |
| **3** | `3.0` | `Work/School` | `No` |

---

### 2. Two-Way Matrix (Cross-Tabulation)
A **matrix** is a grid that counts how many cases share **two categorical attributes** at the same time.

| | `phone_before_bed`: **Yes** | `phone_before_bed`: **No** | **Total** |
| :--- | :---: | :---: | :---: |
| `role`: **Student** | 8 | 0 | **8** |
| `role`: **Adult** | 0 | 4 | **4** |
| **Total** | **8** | **4** | **12** |

* **How to read a cell:** Look at the intersection! For example, **8** respondents are both a *Student* AND answered *Yes* to using their phone before bed.

---

### 3. Data Types: Categorical vs. Numerical

| Data Type | Meaning | Examples |
| :--- | :--- | :--- |
| **Categorical** | Words or labels that put cases into groups. | `Yes` / `No`, `Student` / `Adult`, `Gaming` / `Social Media` |
| **Numerical** | Numbers you can measure, count, or average. | `4.5` hours, `12` notifications, `3` devices |

---

## Part 2: Python `pandas` Quick Reference

| Python Code | What It Does | Visual Clue |
| :--- | :--- | :--- |
| `pd.read_csv("file.csv")` | Opens your CSV spreadsheet and loads it into a table called `df`. | File $\rightarrow$ Table |
| `df.head()` | Shows the first **5 rows** (cases) of your table. | Top 5 rows |
| `df.info()` | Lists all **column names** (attributes) and their data types. | Column list |
| `pd.crosstab(df["col1"], df["col2"])` | Builds a **two-way matrix** counting two categorical columns. | Grid / Matrix |
| `df["col"].value_counts()` | Counts how many times each category appears in one column. | Tally counts |
| `df.groupby("cat")["num"].mean()` | Finds the **average** of a numerical column for each category group. | Group averages |
| `.plot(kind="bar")` | Draws a **bar chart** from your counts or averages. | Vertical bars |

---

## Part 3: Sentence Frames for Reading & Explaining Charts

Use these frames when writing your **Analytical Summary** or sharing during the **Gallery Walk**:

### Describing a Bar Chart
* *"According to the bar chart, the most common category is **[category name]** with **[number]** respondents."*
* *"The least common category in our survey is **[category name]** with **[number]** respondents."*

### Comparing Two Groups
* *"Respondents who answered **[Group A]** reported an average of **[number]** hours, compared to **[number]** hours for **[Group B]**."*
* *"In our two-way matrix, most **[Row Category]** respondents also answered **[Column Category]**."*

### Sharing a Pattern or Follow-Up Question
* *"One surprising pattern in our data is that **[describe pattern]**."*
* *"Based on these results, a follow-up question I want to investigate next is: **[write question]**?"*