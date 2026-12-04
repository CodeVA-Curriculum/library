## title: "Developing Research & Data Questions"
subjects: Computer Science, Data Science
authors: Sara Barbolish
duration: 90
grades: 9-12
tags: research questions, data questions, exploratory data analysis, unplugged, data science, python

# Developing Research & Data Questions

`⬡ Subject/Topic: Computer Science / Data Science` · `⬡ Duration: 90 min` · `⬡ Grade Band: 9-12

## Summary

In this lesson, students build on the **Data Cycle** framework from \[\[3.7a Introduction to the Data Cycle\]\] to develop strong, investigable **Data Questions**. Students classify candidate questions to distinguish actionable Data Questions from broad, subjective, dead-end, or unethical questions, and practice distilling vague ideas into focused inquiries. Students also compare traditional **Research Projects** (starting with a question) with **Exploratory Data Analysis** (starting with an existing dataset) before drafting their own Data Question and data collection plan in preparation for \[\[3.9 Survey Project: Cybersecurity\]\].

| Grade Level: 9-12 | Topic Area: Data & Analysis, Algorithms & Programming | Estimated Lesson Duration: 90 min. | 
| ----- | ----- | ----- | 

## Learning Objectives

> \[!abstract\] The students will be able to . . .
>
> 1. Compare and contrast a traditional research project and an exploratory data analysis (EDA) within the Data Cycle.
>
> 2. Distinguish between questions that can be answered with data and questions that are too broad, subjective, dead-end, or unethical, and refine them into actionable Data Questions.
>
> 3. Formulate a specific, objective, and fruitful Data Question alongside a feasible data collection or acquisition plan.

## Standards Alignment

| Subject Area | Standards | 
| ----- | ----- | 
| Computer Science (Virginia CSF SOLs) | • **DA.1:** The student will use a data-driven process to solve a problem or answer a question.  • **DA.2:** The student will collect, store, clean, and organize data to support analysis.  • **DA.5:** The student will evaluate the validity, reliability, and ethical implications of data.  • **IC.1–4:** The student will examine the social, economic, and privacy impacts of computing and data collection. | 
| Data Science (Virginia SOLs) | • **DS.1:** The student will identify specific examples of real-world problems that can be effectively addressed using data science.  • **DS.2:** The student will formulate questions that can be addressed with data and design a plan to collect or acquire relevant data. | 

## Materials

* Sticky notes or dot stickers in three colors (green, yellow, red)

* Pre-printed question strips or whiteboard/projector display of sample questions

* \[\[Research Question Flowchart Worksheet\]\] (1 per student/group)

* \[\[Data Question Worksheet\]\] (1 per student/group)

* Student computers with internet access (for exploring Kaggle datasets or the *World Happiness Report*)

* \[\[Lesson 3.7b Exit Ticket\]\] (1 per student)

## Vocabulary

| Term | Definition | 
| ----- | ----- | 
| **Research Project** | An investigation following the traditional Data Cycle: (1) choose a topic of interest, (2) ask a specific question, (3) collect or acquire data, (4) perform data analysis, (5) draw a conclusion, and (6) ask a new question. | 
| **Exploratory Data Analysis (EDA)** | An industry approach where a data scientist starts with an existing dataset to "make sense of it": (1) acquire/collect data, (2) explore the data, and (3) ask a specific question—at which point it merges into the traditional research cycle. | 
| **Data Question** | A specific, objective question that can be answered with data, facilitates multi-variable data analysis, and leads to deeper questions and broader understanding. | 
| **Broad Question** | A starting-point question that cannot be answered directly because it is too vague or undefined (e.g., *"What makes you a good athlete?"*), requiring breakdown into narrower Data Questions. | 
| **Subjective Question** | A question rooted in personal opinion that cannot be answered with data as written unless reframed around measurable public perception (e.g., *"What is the best book ever written?"* $\rightarrow$ *"What is a common favorite book?"*). | 
| **"Dead-End" Question** | A question that can be answered with a single fact, figure, or lookup value (e.g., *"How many people live in the United States?"*) and therefore does not support deeper data analysis. | 
| **Unethical Question** | A question that cannot be responsibly investigated because answering it would require infringing on privacy or causing harm during data collection. | 

## Before the Lesson

Prepare a board or wall space with sample questions and set out green, yellow, and red sticky notes or dot stickers at each table. Print copies of the **Research Question Flowchart Worksheet**, the **Data Question Worksheet**, and the **Lesson 3.7b Exit Ticket**.

Remind students of the six stages of the Data Cycle from \[\[3.7a Introduction to the Data Cycle\]\]. Frame today's lesson as zooming in on **Stage 1 (Question/Problem Formulation)**—learning how to turn broad curiosity into a testable Data Question—and previewing how they will design their community survey for \[\[3.9 Survey Project: Cybersecurity\]\].

## Lesson Outline

| \#  | Activity                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Annotations & Notes                                                                                                                                                                                                                      |     |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| 1   | **Warm-Up: Brainstorming Project Topics (10 min):** Tell students that today they will practice turning personal curiosity into a testable Data Science investigation. Have students write in their journals:  \> \[!question\] Journal Brainstorm Prompts  \> 1. One topic you are interested in  \> 2. One issue you are passionate about  \> 3. One topic (related to technology, society, or everyday life) you would like to know more about  Invite 2–3 students to share out a topic if they choose to.                                                                                                                                                                                                                                                                                                                              | Provide a few sample topics from previous classes or Unit 3 themes (e.g., screen time, social media algorithms, online privacy) if students get stuck.                                                                                   |     |
| 2   | **Unplugged Activity: Can It Be Answered with Data? (20 min):** Display the following candidate questions on the board:  • *Does a person's height help them play basketball?*  • *What is the best book ever written?*  • *How do I make more friends?*  • *Who is the greatest athlete of all time?*  • *How can I save the environment?*  • *Is the Earth's temperature increasing?*  • *Who was Alexander the Great?*  • *What is the most popular clothing brand?*  • *Are girls more successful in school than boys are?*  Give students **green** (can be answered with data), **yellow** (partially/needs refinement), and **red** (cannot be answered with data) sticky notes to classify each question. In small groups, students pick one "green" question and describe what the dataset (cases and attributes) would look like. | **Formative Check:** Watch where students place sticky notes; check in with students who consistently misclassify dead-end or subjective questions. Pre-printing questions on large sticky notes makes tactile sorting easier in Step 3. |     |
| 3   | **Distilling Questions: Research Project Approach (20 min):** Create columns on a board for **Too Broad**, **Subjective**, **Dead-End**, and **Unethical**. Sort the yellow and red questions as a class, explaining why each falls into its category.  Model selecting one broad or subjective question and using the \[\[Research Question Flowchart Worksheet\]\] together as a class to distill it into an actionable **Data Question**. Then, break students into small groups to take one member's Warm-Up topic through the flowchart and identify the required **cases**, **attributes**, and **data collection method** (survey vs. existing dataset).                                                                                                                                                                             | **Optional Discussion:** Ask students why working through the flowchart with a *Too Broad* question prepares a data scientist better than starting with an already-"green" question.                                                     |     |
| 4   | **Exploratory Data Analysis (EDA) Approach (20 min):** Present students with an existing dataset such as the *World Happiness Report* (or have them briefly browse *Kaggle Datasets*). Have students inspect the available attributes and brainstorm questions the dataset could answer (e.g., *"Are richer countries happier?"*, *"Do countries with more freedom trust their government more?"*).  Use the \[\[Data Question Worksheet\]\] together to refine one of those exploratory questions into a specific Data Question. Conclude by explicitly comparing **Research Projects** (Question $\rightarrow$ Data) and **Exploratory Data Analysis** (Data $\rightarrow$ Question).                                                                                                                                                     | Check that students can identify the *cases* (rows) and *attributes* (columns/variables) of the dataset without heavy scaffolding.                                                                                                       |     |
| 5   | **Exit Ticket: Your Data Question Plan (20 min):** Students independently select a question they would like to investigate (either from their group brainstorm or an EDA dataset, with an eye toward \[\[3.9 Survey Project: Cybersecurity\]\]) and complete the \[\[Lesson 3.7b Exit Ticket\]\], identifying their project type, refined Data Question, and planned data source.                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Collect exit tickets to verify that questions are objective, ethical, and cannot be answered with a single Google search.                                                                                                                |     |

## Assessment Strategies

### Lesson 3.7b Exit Ticket: Research Question & Data Plan

Students identify whether their proposed investigation is a **Research Project** or an **Exploratory Data Analysis**, write their refined **Data Question**, and specify what data (cases, attributes, and source/collection method) they will use.

|                                 | *Exemplary*                                                                                                                             | *Proficient*                                                                                                     | *Developing*                                                                                          |     |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | --- |
| **Project Type Classification** | Accurately identifies whether the project is a Research Project or an Exploratory Data Analysis and aligns the data plan accordingly.   | Accurately identifies the project type (Research Project vs. Exploratory Data Analysis).                         | Misidentifies the project type or leaves it blank.                                                    |     |
| **Specific & Objective**        | Question is sharply distilled from broad ideas, completely free of bias, and frames any subjective topic around measurable perceptions. | Question is reasonably specific and objective, though minor wording tweaks would clarify variables.              | Question remains overly broad/vague or relies on personal opinion.                                    |     |
| **Fruitful & Data-Answerable**  | Question cannot be answered with a simple Google search, compares multiple attributes, and naturally sparks follow-up questions.        | Question is answerable with data and requires more than a single-number lookup.                                  | Question is a "dead-end" single fact/lookup or cannot be answered with data.                          |     |
| **Data Collection & Ethics**    | Identifies realistic cases, clear measurable attributes, and an ethical, feasible acquisition/collection plan.                          | Identifies appropriate cases and attributes with a plausible collection method, though scope may need narrowing. | Cases or attributes are missing/vague, or the collection method is unfeasible or compromises privacy. |     |

## Some Accommodations & Extensions

**For ELL Students:** Provide a reference guide showing side-by-side examples of *Broad*, *Subjective*, and *Dead-End* questions transformed into *Data Questions*, along with question-stem frames (e.g., *"How does \[Attribute A\] vary across \[Cases\]?"* or *"What factors do people associate with \[Topic\]?"*). When using the reading extension, provide Newsela articles adjusted to an appropriate reading level and language.

**For students with physical or cognitive disabilities:** Adapt the sticky-note board activity using a collaborative digital board (such as Jamboard/Padlet) or allow students to hold up colored voting cards from their desks. Provide pre-printed guiding questions and allow verbal explanations for the flowchart and exit ticket.

**Extensions:**

* **Data Science in the World Article Analysis:** Break students into groups and assign each student an article (e.g., *Can Disgusting Images Motivate Good Public Health Behavior?*, *More than a Million Reasons for Hope: Youth Disconnection in America Today*, or *One-fifth of Reptiles Worldwide Face Risk of Extinction, Study Finds*). Students complete the *Worksheet: Data Science in the World* to reverse-engineer the author's research question, cases, attributes, and follow-up questions, then share summaries with the class.

* **Question Transformation Workshop:** Challenge students to take a single "dead-end" question (e.g., *"What is the most popular clothing brand?"*) and rewrite it into three distinct Data Questions—one focused on trends over time, one on demographic comparisons, and one on public perception.

> \[!info\]- License & Attribution
> This work is licensed under a [CC-BY-SA-NC 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). Attribute to "CodeVA 2022" or "Sara Fergus for CodeVA 2022"