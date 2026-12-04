---
title: "Survey Project: Cybersecurity"
subjects: Computer Science, Data Science
authors: Sara Barbolish
duration: 180
grades: 9-12
tags: cybersecurity, survey project, data representation, data cycle, python, pandas
---

&nbsp;

# Survey Project: Cybersecurity

*Lesson 3.9 of Unit 3: Analyzing Data to Understand the Internet & Society by Sara Fergus*

`⬡ Subject/Topic: Computer Science / Data Science` · `⬡ Duration: 180 min (2–3 Class Periods)` · `⬡ Grade Band: 9-12`

---

## Summary

In this summative Unit 3 project, students apply the full **Data Cycle** from [[3.8 The Data Cycle]] and their Python data analysis skills from [[3.1 Screen Time Survey Lab: Data Science Intro]] to investigate cybersecurity risks, threats, and concerns among community members. Drawing on their studies of technical security in [[3.6 Basic Technical Internet Security]] and online privacy in [[3.7 Privacy & the Commerce of the Internet]], students formulate an ethical Data Question, design and administer a community cybersecurity survey, and analyze the results using Python (`pandas` and visualization libraries). To communicate their findings to diverse audiences, students pair traditional Python statistical charts with a creative, human-centered **"Dear Data"-inspired visual representation** that tells a compelling story about community digital safety.

| Grade Level: 9-12 | Topic Area: Data & Analysis, Cybersecurity, Impacts of Computing | Estimated Lesson Duration: 180 min. |
| :---- | :---- | :---- |

---

## Learning Objectives

> [!abstract] The students will be able to . . .
> 1. Formulate an ethical, specific Data Question and design a survey to investigate cybersecurity habits, risks, or concerns in their community.  
> 2. Clean, structure, and analyze multivariate survey data in Python using `pandas` tables and cross-tabulations.  
> 3. Create and interpret both traditional Python visualizations and a creative, non-traditional data representation (with an explicit key) to communicate cybersecurity findings.

---

## Standards Alignment

| Subject Area | Standards |
| :---- | :---- |
| Computer Science (Virginia CSF SOLs) | • **DA.1:** The student will use a data-driven process to solve a problem or answer a question.<br>• **DA.2:** The student will collect, store, clean, and organize data to support analysis.<br>• **DA.5:** The student will evaluate the validity, reliability, and ethical implications of data.<br>• **CYB.1–3:** The student will analyze cybersecurity threats, vulnerabilities, and protective practices.<br>• **IC.1–4:** The student will examine the social, economic, and privacy impacts of computing and data collection. |
| Data Science (Virginia SOLs) | • **DS.6:** The student will select, create, and interpret visual representations of univariate and multivariate data.<br>• **DS.10:** The student will communicate findings from data analyses clearly using appropriate representations. |

---

## Materials

- [[Cybersecurity Survey Project Guide & Rubric]] (1 per student/team)  
- Sample "Dear Data" cybersecurity/digital-habit visualization cards for inspiration  
- Student computers with digital survey tools (e.g., Google Forms) and Python (`pandas`, `matplotlib`/`seaborn`)  
- Postcards, cardstock, colored pencils, markers, or digital drawing tools (for the non-traditional data representation)  
- Student journals

---

## Vocabulary

| Term | Definition |
| :---- | :---- |
| **Personally Identifiable Information (PII)** | Any data that could potentially identify a specific individual; must be excluded or anonymized in ethical survey research. |
| **Multivariate Table** | A structured dataset where each row represents an individual survey respondent (case) and each column represents a survey question (attribute). |
| **Two-Way Matrix (Cross-Tabulation)** | A grid summarizing counts or proportions across two intersecting categorical attributes (e.g., *Uses Password Manager* vs. *Experienced Account Breach*). |
| **Non-Traditional Data Representation** | A bespoke, visual encoding (inspired by *Dear Data* or historical artifacts like the Inca *quipu*) that uses color, shape, position, and texture—paired with a clear key—to tell a multivariate data story. |
| **Data Communication** | The final stage of the Data Cycle, in which analysts tailor visualizations, methodology notes, and actionable takeaways to an audience. |

---

## Before the Lesson

Review students' exit tickets or Data Questions from [[3.8 The Data Cycle]] to ensure every student or pair has a focused, ethical cybersecurity topic (e.g., password reuse, two-factor authentication adoption, phishing awareness, public Wi-Fi habits, or smart-device privacy concerns). Prepare 3–4 example *Dear Data* cards (and optionally an image of an Inca *quipu*) to illustrate how multiple variables can be encoded visually outside standard bar and pie charts.

Remind students of ethical data collection practices from [[3.7 Privacy & the Commerce of the Internet]] and [[3.8 The Data Cycle]]: surveys must be anonymous, collect zero PII or actual passwords/sensitive credentials, and obtain informed respondent consent.

---

## Lesson Outline

| #   | Activity                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Annotations & Notes                                                                                                                                                                                 |
| :-- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Phase 1: Question Formulation & Ethical Survey Design (45 min):** Review the project prompt and rubric in the [[Cybersecurity Survey Project Guide & Rubric]]. Working individually or in pairs, students finalize a driving cybersecurity Data Question and draft a 5–8 question anonymous survey covering demographics/roles (e.g., student vs. adult family member), security behaviors, and perceived risks.<br><br>Pairs conduct a quick peer-review swap using the checklist below:<br><br>> [!question] Survey Peer-Review Checklist<br>> 1. Does every question avoid collecting PII or sensitive security details?<br>> 2. Are response choices standardized (e.g., Likert scales, clear categories, numeric ranges) for clean Python analysis?<br>> 3. Can at least two attributes be compared in a two-way matrix or multivariate chart?<br><br>Students launch their approved survey to gather at least 15–20 community responses (classmates, family members, teachers). | **Facilitator Check:** Approve every survey before distribution to verify anonymity and ensure questions cannot be answered with a single factual lookup.                                           |
| 2   | **Phase 2: Data Processing & Python Analysis (55 min):** Once survey responses are collected, students export the results to a CSV and import them into a Python notebook. Students:<br>1. **Clean & Process:** Rename long survey question headers into concise attribute names, handle missing or prank entries, and inspect data types with `pandas`.<br>2. **Analyze & Visualize:** Generate summary statistics, at least one two-way cross-tabulation (`pd.crosstab()`), and at least **two traditional Python visualizations** (e.g., grouped bar chart, stacked bar chart, or box/scatter plot) revealing key trends.                                                                                                                                                                                                                                                                                                                                                            | Encourage students to look for relationships across groups (e.g., *"Do respondents who have experienced a phishing attempt use 2FA at higher rates than those who haven't?"*).                      |
| 3   | **Phase 3: Non-Traditional "Dear Data" Representation (45 min):** Introduce how non-traditional visual representations communicate human stories within data—briefly showing an Inca *quipu* and *Dear Data* postcard examples where color, line style, and placement encode multiple attributes simultaneously.<br><br>Challenge students to create a **hand-drawn or digitally illustrated "Dear Data" postcard** representing a subset of their cybersecurity survey data (e.g., 15–20 respondents encoded as glyphs, symbols, or woven patterns), complete with a **clear legend/key** on the back.                                                                                                                                                                                                                                                                                                                                                                                 | **Differentiation:** Fast finishers can encode 4–5 attributes per respondent in their creative visualization, while students needing scaffolding can focus on clearly encoding 2–3 core attributes. |
| 4   | **Phase 4: Cybersecurity Showcase & Reflection (35 min):** Host a gallery walk or brief 3-minute group presentations. Each team presents:<br>1. Their driving cybersecurity Data Question and survey sample.<br>2. Their traditional Python charts and key statistical takeaways.<br>3. Their *Dear Data* visual representation, explaining how to read the key and what human story emerges from the data.<br><br>Conclude with a class synthesis of actionable cybersecurity recommendations for their school community and a final journal reflection.                                                                                                                                                                                                                                                                                                                                                                                                                               | During presentations, prompt peers to ask follow-up questions—demonstrating how Stage 6 (*Data Communication*) restarts the Data Cycle.                                                             |

---

## Assessment Strategies

### Summative Assessment: Cybersecurity Survey Project Portfolio

Students submit a complete project portfolio containing: (1) their approved survey and cleaned CSV dataset, (2) their Python analysis notebook with traditional visualizations, (3) their non-traditional *Dear Data* visualization with key, and (4) an analytical summary with cybersecurity recommendations.

|  | *Exemplary* | *Proficient* | *Developing* |
| :---- | :---- | :---- | :---- |
| **Ethical Survey & Tidy Dataset** | Survey directly addresses a clear cybersecurity Data Question, protects respondent anonymity, and yields a clean, well-structured multivariate CSV. | Survey addresses a relevant cybersecurity topic ethically and produces a usable CSV with minor formatting issues. | Survey collects sensitive/unethical info, lacks clear structure, or yields incomplete/unusable data. |
| **Traditional Python Analysis** | Uses `pandas` accurately to clean data, compute cross-tabulations, and produce at least two well-labeled, insightful charts. | Uses `pandas` to summarize data and produce two accurate charts with basic titles and axis labels. | Python code contains errors, omits required charts, or misrepresents the survey data. |
| **Non-Traditional Representation & Key** | Creative visualization accurately encodes multiple attributes per respondent without clutter, supported by a complete, intuitive key. | Creative visualization accurately represents the dataset and includes a functional key explaining visual symbols. | Representation is inaccurate, lacks a key, or does not reflect the collected survey data. |
| **Communication & Cybersecurity Insight** | Clearly synthesizes findings across representations, offers evidence-based cybersecurity advice, and identifies logical next questions. | Accurately explains what both representations show and connects findings to a cybersecurity concept. | Explanation merely reads numbers without interpretation or fails to connect to cybersecurity. |

---

## Some Accommodations & Extensions

**For ELL Students:** Provide a bilingual or visual vocabulary guide covering cybersecurity terms (*phishing, 2FA, encryption, PII*) and data representation terms (*matrix, table, key/legend*), along with presentation sentence frames (e.g., *"In our creative representation, each [symbol] represents [case], while the color indicates [attribute]..."*).

**For students with physical or cognitive disabilities:** Allow students to design their non-traditional representation using digital shapes/icons instead of fine-motor hand drawing, provide modular `pandas` starter templates for cleaning and plotting, and allow recorded video walkthroughs or small-group presentations in place of whole-class speaking.

**Extensions:**

- **Comparative Sub-Group Analysis in Python:** Challenge students to segment their survey respondents (e.g., students under 18 vs. adults over 18) using `groupby()` in `pandas` to test whether age or daily internet usage correlates with stronger cybersecurity habits.  
- **School Community Awareness Campaign:** Partner with the school's technology coordinator or student newspaper to publish top student findings and data-backed digital safety tips.

---

> [!info]- License & Attribution
> This work is licensed under a [CC-BY-SA-NC 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). Attribute to "CodeVA 2023" or "Sara Fergus for CodeVA 2023"