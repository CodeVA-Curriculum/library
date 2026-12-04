---
title: "Screen Time Survey Lab: Data Science Intro"
subjects: Computer Science, Data Science
authors: Sara Barbolish
duration: 90
grades: 9-12
tags:
---
&nbsp;

# Screen Time Survey Lab: Data Science Intro

*Lesson 3.1 of Unit 3: Analyzing Data to Understand the Internet & Society by Sara Fergus*

`⬡ Subject/Topic: Computer Science Foundations · `⬡ Duration: 90 min` · `⬡ Grade Band: 9-12`

---

## Summary

In this introductory data science lab, students launch Unit 3's essential question: *"What is going on in our relationship to the Internet?"* by designing, conducting, and analyzing a survey on screen time habits. Drawing on unplugged and computational data representation concepts, students compare how two-way **matrices**, multivariate **tables**, and visual representations organize survey responses before importing their collected dataset into Python (`pandas` and `matplotlib`/`seaborn`) to generate initial visualizations and summary insights. This foundational lab establishes the tabular data structures and visualization patterns students will build upon throughout the unit, culminating in [[3.9 Survey Project: Cybersecurity]].

| Grade Level: 9-12 | Topic Area: Data & Analysis, Algorithms & Programming | Estimated Lesson Duration: 90 min. |
| :---- | :---- | :---- |

---

## Learning Objectives

> [!abstract] The students will be able to . . .
> 1. Design a structured 3–5 question survey to collect categorical and numerical data about community members' screen time habits.  
> 2. Organize and compare multivariate survey data using two-way matrices, structured tables (rows as cases, columns as attributes), and Python DataFrames.  
> 3. Use Python (`pandas` and basic plotting libraries) to summarize and visualize screen time survey findings and communicate key patterns.


---

## Standards Alignment

| Subject Area | Standards |
| :---- | :---- |
| Computer Science (Virginia CSF SOLs) | • **DA.1:** The student will use a data-driven process to solve a problem or answer a question.<br>• **DA.2:** The student will collect, store, clean, and organize data to support analysis.<br>• **DA.5:** The student will evaluate the validity, reliability, and ethical implications of data.<br>• **IC.1–4:** The student will examine the social, economic, and privacy impacts of computing and data collection. |
| Data Science (Virginia SOLs) | • **DS.6:** The student will select, create, and interpret visual representations of univariate and multivariate data.<br>• **DS.10:** The student will communicate findings from data analyses clearly using appropriate representations. |

---

## Materials

- Sticky notes or manipulatives (e.g., blocks, tally counters) for the classroom warm-up matrix  
- Whiteboard or projector for displaying live class survey data  
- [[Screen Time Survey Design & Collection Guide]] (1 per student/pair)  
- Student computers with Python environment (Jupyter Notebook / VS Code with `pandas` and `matplotlib` installed)  
- [[3.1 Screen Time Survey Lab Starter Notebook]] (`.ipynb` template)  
- Student journals

---

## Vocabulary

| Term                                 | Definition                                                                                                                                                                                    |
| :----------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Data Representation**              | A way to visualize and organize collected information (e.g., tally marks, matrices, tables, charts, or creative visual encodings).                                                            |
| **Matrix**                           | A basic two-way grid showing counts of intersecting attributes, where each cell represents the number of data points sharing the corresponding row and column attributes.                     |
| **Table (DataFrame)**                | A structured way to represent multivariate data where each row is an individual data point (case/respondent) and each column is an attribute (survey question/variable).                      |
| **Case (Observation)**               | A single unit of analysis or respondent in a dataset (represented as one row in a table).                                                                                                     |
| **Attribute (Variable)**             | A specific characteristic, measurement, or survey response recorded for each case (represented as one column in a table).                                                                     |
| **Univariate vs. Multivariate Data** | Data involving a single attribute per case (*univariate*) versus multiple simultaneous attributes per case (*multivariate*), which allows analysts to explore relationships across variables. |

---

## Before the Lesson

Set up a physical two-way matrix on a front table or whiteboard with axes for **Primary Device Usage** (*Phone/Tablet* vs. *Laptop/Console*) and **Daily Screen Time** (*Under 3 Hours* vs. *3+ Hours*). Prepare a quick digital class form (Google Forms or CSV template) and verify that students can open the [[3.1 Screen Time Survey Lab Starter Notebook]] in their Python environment.

Frame Unit 3 by introducing its overarching essential question: *"What is going on in our relationship to the Internet?"* Explain  that before investigating the history, economy, and security of the Internet, students will act as data scientists—collecting real screen time data and learning how Python represents and visualizes tabular datasets.

---

## Lesson Outline

| #   | Activity                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Annotations & Notes                                                                                                                                                                                                                       |
| :-- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Warm-Up: Physical Matrix to Multivariate Table (15 min):** As students enter, give each student a counter or sticky note to place in a two-way classroom matrix comparing **Phone Brand** (*iPhone* vs. *Andriod/Other*) and **Daily Screen Time** ($< 3\text{ hrs}$ vs. $3+\text{ hrs}$). Have students answer in their journals:<br>> [!question] Warm Up<br>> 1. What is one thing you notice about our class screen time matrix?<br>> 2. What is one thing you wonder about our class screen time matrix?<br>> 3. What is one research question that can be answered with our screen time matrix?<br><br>Next, display a 5-column multivariate table (rows = individual students; columns = *Phone Brand*, *Daily Hours*, *Most Used App Category*, *Notifications/Day*, *Sleep Impact*). Facilitate a brief comparison:<br><br>> [!question] Representation Discussion Prompts<br>> 1. What can we learn immediately from the two-way matrix that is harder to see at a glance in the full table?<br>> 2. What questions can the multivariate table answer that the two-way matrix cannot?<br><br>Ask 2–3 students to share out. | Guide students to recognize that matrices summarize aggregate counts cleanly with minimal clutter, whereas tables preserve individual respondents' records across multiple attributes, enabling richer cross-variable analysis in Python. |
| 2   | **Designing & Piloting the Screen Time Survey (25 min):** In pairs, students use the [[Screen Time Survey Design & Collection Guide]] to write a 3–5 question survey investigating screen time habits among peers or community members (e.g., hours by activity type, app categories, evening device use, self-reported distraction). Ensure questions mix categorical choices (for clean grouping) and numerical values (for averages/distributions).<br><br>Students administer their survey to 6–10 classmates (or combine responses into a shared class CSV) and record the raw data in tabular format.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | **Formative Check:** Review survey drafts before collection to ensure response options are standardized (e.g., consistent units like *minutes* vs. *hours*) so the resulting CSV loads cleanly into `pandas`.                             |
| 3   | **Python Lab: Loading & Visualizing Survey Data (35 min):** Students export or enter their survey responses into a CSV and open [[3.1 Screen Time Survey Lab Starter Notebook]]. Following the guided scaffold, students:<br>1. Load the CSV into a `pandas` DataFrame (`pd.read_csv()`) and inspect rows (cases) and columns (attributes) using `.head()` and `.info()`.<br>2. Generate a two-way cross-tabulation (`pd.crosstab()`) mirroring the physical matrix from the warm-up.<br>3. Create at least two basic visualizations (e.g., bar chart of categorical habits, histogram or scatter plot of screen time hours) using `matplotlib` or `pandas` `.plot()`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Differentiation:** Provide a pre-cleaned sample screen time CSV for students who need extra support with formatting or who finish data collection late, ensuring all students get hands-on `pandas` plotting practice.                  |
| 4   | **Gallery Share-Out & Reflection (15 min):** Pairs display one Python chart alongside a 2–3 sentence summary explaining what their representation shows and one surprising pattern in their community's screen time habits. Students should use [this template](https://docs.google.com/presentation/d/11nOPr96PryBZkdXevcvQrNM273jOP5ao6VswcJCw2hc/edit?usp=sharing) to prepare. <br><br>You may choose to have students present to the class, or work up to that. In the final lesson of the unit, students will be repeating a similar project. You may choose to have students share with just their table for this one, in preparation for full-class share out at the end of the unit.<br><br>Students complete a brief reflection in their journals:<br><br>> [!example] Reflection Prompt<br>> Compare your raw survey table, your two-way cross-tabulation, and your Python chart. Which representation best communicated your most interesting finding, and what follow-up question would you ask next?                                                                                                                       | Connect students' follow-up questions to the iterative nature of data science—foreshadowing [[3.8 The Data Cycle]] and [[3.9 Survey Project: Cybersecurity]].                                                                             |
|     |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                                                                                                                                                                                                                                           |

---

## Assessment Strategies

### Screen Time Survey & Python Visualization Lab

Students submit their survey instrument, tabular CSV dataset, Python notebook containing `pandas` summary tables and visualizations, and a written analytical summary. They may submit their analytical summary through the slide show from the share-out, or create a separate prose summary individually. 

|                                | *Exemplary*                                                                                                                                                                   | *Proficient*                                                                                                                     | *Developing*                                                                                                 |
| :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **Survey & Table Structure**   | Survey includes 3–5 clear, well-structured questions with standardized response formats; data is accurately organized into a tidy table (rows = cases, columns = attributes). | Survey includes 3–5 relevant questions and data is organized into a usable table, though minor inconsistencies require cleaning. | Survey has fewer than 3 questions, ambiguous prompts, or disorganized data that cannot be cleanly tabulated. |
| **Python Data Representation** | Accurately uses `pandas` to inspect the DataFrame, produce a two-way summary table, and generate at least two clean, properly labeled visualizations.                         | Uses `pandas` to load the dataset and generate at least one accurate visualization with basic labels.                            | Code fails to load the dataset properly or produces inaccurate/unlabeled representations.                    |
| **Analytical Summary**         | Provides a clear, insightful summary accurately interpreting patterns across multiple attributes and posing a logical follow-up question.                                     | Accurately describes what is represented in the table and chart with at least one valid observation.                             | Summary is missing, overly vague, or misinterprets the visual representation.                                |

---

## Some Accommodations & Extensions

**For ELL Students:** Provide a visual vocabulary reference sheet defining *matrix*, *table*, *case*, *attribute*, and key `pandas` functions (`read_csv`, `crosstab`, `plot`), alongside sentence frames for interpreting charts (e.g., *"According to the bar chart, respondents who [Attribute A] reported [Attribute B]..."*).

**For students with physical or cognitive disabilities:** Allow students to collect survey data digitally using accessible forms rather than paper tallying and offer verbal check-ins in place of written summaries.

**Extensions:**

- **Non-Traditional "Dear Data" Screen Time Postcard:** Inspired by Giorgia Lupi and Stefanie Posavec's *Dear Data* project, have students track their own personal phone notifications or screen pickups for 48 hours and design a hand-drawn, non-traditional visual encoding (complete with a legend/key) to tell their personal data story alongside their Python chart.  
- **Cultural Perspectives on Data Visualization:** Assign the article *Even Graphics Can Speak With a Foreign Accent* and discuss how standard chart conventions reflect specific cultural norms and what nuances might be gained or lost in creative vs. traditional representations.

---

> [!info]- License & Attribution
> This work is licensed under a [CC-BY-SA-NC 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). Attribute to "CodeVA 2023" or "Sara Fergus for CodeVA 2023"