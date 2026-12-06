# Lesson 3.9: Cybersecurity Survey Project Guide & Rubric

**Name(s):** __________________________________________ &nbsp;&nbsp;&nbsp;&nbsp; **Date:** ________________

## Essential Question & Project Goal
> *"How can we use structured survey data to understand real-world cybersecurity habits, risks, and behaviors in our community—and recommend practical ways to stay safer online?"*

In this project, you will move through the **Data Cycle** to investigate a cybersecurity topic of your choice. You will write a clear, measurable **Data Question**, design an ethical and standardized survey, collect and clean responses, analyze patterns and build visualizations, and communicate evidence-backed recommendations.

---

## Project Roadmap & Deliverables

| Phase | Data Cycle Stage | Core Deliverable |
| :--- | :--- | :--- |
| **1. Question & Ethics Plan** | Question / Problem Formulation | A focused, unbiased **Data Question** and privacy/ethics plan. |
| **2. Survey Design** | Data Acquisition & Collection | A **5–7 question survey** mixing categorical and numerical items with clear units/options. |
| **3. Data Cleaning & Table** | Data Processing | A clean, organized dataset (rows = **cases**, columns = **attributes**) with documented cleaning steps. |
| **4. Visuals & Analysis** | Data Visualization, Modeling & Analysis | At least **two clear visualizations** (e.g., bar chart, grouped comparison, crosstab/histogram) and written analysis of patterns and limitations. |
| **5. Findings & Next Steps** | Data Communication | A concise presentation or report sharing key findings, practical cybersecurity recommendations, and a follow-up Data Question. |

---

## Phase 1: Question Formulation & Cybersecurity Ethics

Before writing survey questions, narrow your topic to a specific behavior or habit that can be measured across respondents.

### Strong vs. Weak Cybersecurity Data Questions
* **Too Broad / Vague:** *"Are people safe online?"* $\rightarrow$ **Better:** *"How do password habits and two-factor authentication (2FA) use differ between students and adults in our school community?"*
* **Leading / Biased:** *"Don't you agree that clicking unknown links is dangerous?"* $\rightarrow$ **Better:** *"How often do respondents report clicking links from unfamiliar senders, and how does that vary by device type?"*

### Privacy & Ethics Rules (Mandatory)
1. **Anonymity First:** Do **not** collect names, student IDs, emails, real passwords, or sensitive account details.
2. **Informed Consent:** Tell respondents what the survey is for, how long it takes, and that participation is voluntary.
3. **Avoid Harm / Social Pressure:** Frame questions neutrally so respondents don't feel judged for admitting risky habits (like reusing passwords or skipping updates).

### Phase 1 Workspace
* **My Cybersecurity Data Question:** ____________________________________________________________________
* **Target Respondents & Sample Goal:** __________________________________________________________________
* **How I will protect respondent privacy & avoid leading wording:** __________________________________________

---

## Phase 2: Designing a Standardized Survey

Create **5 to 7 questions** that directly help answer your Data Question.

* **Categorical Attributes:** Fixed choices or labels (e.g., `uses_2fa`: `Yes`, `No`, `Not Sure`; `primary_browser`: `Chrome`, `Safari`, `Edge`, `Firefox`, `Other`).
* **Numerical Attributes:** Measurable numbers with explicit units and no ranges or text (e.g., `password_reuse_count`: whole number of accounts sharing a password; `daily_updates_delayed`: number of days).

| Attribute Name (`snake_case`) | Survey Question Wording    | Type (`Categorical` / `Numerical`) | Response Choices or Exact Units |
| :---------------------------- | :------------------------- | :--------------------------------- | :------------------------------ |
| `respondent_id`               | *(Assigned automatically)* | Qualiltative                       | Whole number (`1`, `2`, `3`...) |
|                               |                            |                                    |                                 |
|                               |                            |                                    |                                 |
|                               |                            |                                    |                                 |
|                               |                            |                                    |                                 |
|                               |                            |                                    |                                 |
|                               |                            |                                    |                                 |

---

## Phase 3: Data Collection & Data Processing

1. **Collect Responses:** Gather responses from your target group (aim for at least **10–15 responses** so patterns are meaningful).
2. **Clean Your Data:** Inspect your raw table before analyzing it:
   * Standardize capitalization and spelling in categorical columns (e.g., make `"yes"`, `"YES"`, and `"Yes"` all `"Yes"`).
   * Convert numerical entries to clean numbers (remove text like `"about 3"` or `"none"` $\rightarrow$ `0`).
   * Handle missing, duplicate, or obviously invalid entries consistently and record what you changed.

### Data Cleaning Log
* **Total raw responses collected:** _______ &nbsp;&nbsp;&nbsp;&nbsp; **Final clean cases in dataset:** _______
* **Changes & cleaning decisions made:** ___________________________________________________________________

---

## Phase 4: Visualization, Modeling & Analysis

Create **at least two data visualizations** (using Python/pandas/matplotlib) that highlight different aspects of your survey data. Every chart must include:
* A descriptive **title**
* Clear **axis labels** (including units for numerical values)
* Readable category labels or legends

### Analysis Prompts
1. **Key Patterns:** What do your charts and summary statistics show about your respondents' cybersecurity habits?
2. **Cross-Attribute Comparison:** What pattern or relationship did you notice when comparing two attributes (such as a group average or two-way matrix)?
3. **Limitations & Bias:** What limits your conclusions (e.g., small sample size, self-reporting bias, non-random sample)?

---

## Phase 5: Communicating Findings & Next Steps

Prepare a short **presentation or summary sheet** (3–5 slides or 1 structured report) covering:
1. Your **Data Question** and **who** responded.
2. Your **visualizations** and **top findings** (backed by specific numbers/counts).
3. **1–2 practical cybersecurity recommendations** tailored to your findings.
4. **A follow-up Data Question** for a future round of the Data Cycle.

---

## Project Grading Rubric (20 Points Total)

| Criterion | Exemplary (4 pts) | Proficient (3 pts) | Developing (2 pts) | Beginning (1 pt) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Data Question & Ethics** | Data Question is specific, measurable, and unbiased; privacy and consent protections are thorough and clearly explained. | Data Question is clear and measurable with minor room for precision; privacy/ethics basics are addressed. | Data Question is broad, somewhat leading, or loosely tied to survey items; ethics notes are brief or incomplete. | Missing a clear Data Question or overlooks basic privacy/ethics safeguards. |
| **2. Survey Design & Data Quality** | Includes 5–7 well-structured questions mixing categorical and numerical types with clear units/options; data cleaning is thorough and well-documented. | Includes 5–7 mostly clear questions with mixed types; basic data cleaning is completed and noted. | Fewer than 5 or more than 7 questions, inconsistent formats/units, or minimal data cleaning. | Survey is incomplete, confusing, or contains uncleaned/unusable data with no log. |
| **3. Visualizations** | Produces $\ge 2$ accurate, well-chosen charts with clear titles, axis labels, units, and legends that directly support the question. | Produces $\ge 2$ charts with titles and labels; minor formatting or unit details could be clearer. | Produces only 1 chart or charts have missing titles/labels/units that make reading harder. | Visualizations are missing or do not match the data being analyzed. |
| **4. Analysis & Limitations** | Accurately interprets specific data values/patterns across attributes and thoughtfully identifies sample or self-report limitations. | Accurately describes main findings and notes at least one realistic limitation of the data. | States basic observations or opinions with limited reference to actual data values or limitations. | Analysis is missing, inaccurate, or merely restates raw numbers without interpretation. |
| **5. Communication & Next Steps** | Presentation/report is clear, well-organized, and engaging, offering practical recommendations and a strong follow-up Data Question. | Presentation/report is clear and structured, including recommendations and a relevant follow-up question. | Presentation/report is partially complete or recommendations/follow-up question are vague. | Communication piece is missing, unclear, or lacks actionable takeaways/next steps. |