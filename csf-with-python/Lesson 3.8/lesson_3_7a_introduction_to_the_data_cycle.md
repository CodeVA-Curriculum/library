---
title: Introduction to the Data Cycle
subjects: Computer Science, Data Science
authors: Sara Barbolish
duration: 90
grades: 9-12
tags: data cycle, unplugged, data science, python
---

&nbsp;

# Introduction to the Data Cycle

*Lesson 3.7a of Unit 3: Analyzing Data to Understand the Internet & Society by Sara Fergus*

`⬡ Subject/Topic: Computer Science / Data Science` · `⬡ Duration: 90 min` · `⬡ Grade Band: 9-12`

---

## Summary

In this lesson, students examine how data scientists move from curiosity to actionable insights using the iterative **Data Cycle**. Building on their hands-on experience collecting and visualizing class habits in [[3.1 Screen Time Survey Lab: Data Science Intro]] and examining web data collection in [[3.4 History of the Internet: Scraping & AI]], students begin with a Data Talk on school district funding before mapping out the six stages of the Data Cycle. Students then apply each stage of the cycle to a real-world school budgeting problem and practice mapping the Data Cycle onto everyday decision-making scenarios in preparation for crafting their own research questions in [[3.7b Developing Research & Data Questions]].

| Grade Level: 9-12 | Topic Area: Data & Analysis, Impacts of Computing | Estimated Lesson Duration: 90 min. |
| :---- | :---- | :---- |

---

## Learning Objectives

> [!abstract] The students will be able to . . .
> 1. Identify and sequence the six iterative stages of the Data Cycle.  
> 2. Describe the actions and purpose of each stage of the Data Cycle within a real-world problem-solving context.  
> 3. Explain how communicating findings generates new questions and restarts the Data Cycle.

---

## Standards Alignment

| Subject Area | Standards |
| :---- | :---- |
| Computer Science (Virginia CSF SOLs) | • **DA.1:** The student will use a data-driven process to solve a problem or answer a question.<br>• **DA.2:** The student will collect, store, clean, and organize data to support analysis.<br>• **IC.1–4:** The student will examine the social, economic, and privacy impacts of computing and data collection. |
| Data Science (Virginia SOLs) | • **DS.1:** The student will identify specific examples of real-world problems that can be effectively addressed using data science. |

---

## Materials

- Projector / display for the Data Talk visualization (*Spending Per Student, By School District*)  
- [[Data Talk Student Handout]] (1 per student)  
- [[Data Cycle Exploration Graphic Organizer]] (1 per student)  
- [[School Spending Understanding the Data Cycle Steps Handout]] (1 per group)  
- Student journals or digital notebooks

---

## Vocabulary

| Term | Definition |
| :---- | :---- |
| **The Data Cycle** | An iterative six-stage process used by data scientists to investigate problems: (1) Question/Problem Formulation, (2) Data Acquisition and Collection, (3) Data Processing, (4) Data Visualization and Representation, (5) Data Modeling and Analysis, and (6) Data Communication. |
| **Question/Problem Formulation** | Developing a meaningful, driving question to investigate through data analysis, grounded in real-world context and free from bias. |
| **Data Acquisition and Collection** | Acquiring data through primary data collection (e.g., surveys, observations) or from a trustworthy secondary source that addresses the driving question. |
| **Data Processing** | Processing, cleaning, and sorting raw data into a structured, useful form so that it can be analyzed using predetermined processes and technology tools. |
| **Data Visualization and Representation** | Visualizing data through appropriate and meaningful charts, graphs, or maps to reveal patterns and relationships. |
| **Data Modeling and Analysis** | Formulating conclusions—including creating models—that answer the driving question, using discovered patterns and trends to drive decision-making. |
| **Data Communication** | Presenting and reflecting on the entire process to effectively and clearly communicate findings to others, which often sparks new questions. |
| **Prototype** | A preliminary model or initial version of a data representation, survey, or analytical approach used to test ideas before full implementation. |

---

## Before the Lesson

Print or share digital copies of the **Data Talk Student Handout**, the **Data Cycle Exploration Graphic Organizer**, and the **School Spending: Understanding the Data Cycle Steps Handout**. Review the *School Spending: Understanding the Data Cycle Steps Sample Responses* to prepare guiding prompts for small-group circulation.

Connect this lesson back to students' prior experiences exploring class data in [[3.1 Screen Time Survey Lab: Data Science Intro]] and examining how internet data is gathered in [[3.4 History of the Internet: Scraping & AI]]. Explain that today's lesson formalizes the end-to-end framework data scientists use across every project they undertake.

---

## Lesson Outline

| #   | Activity                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Annotations & Notes                                                                                                                                                                                                                                                            |
| :-- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Warm-Up: School Funding Data Talk (15 min):** Display the NPR map visualization *Spending Per Student, By School District* (adjusted for regional differences; national average: $\$11,841$) and distribute the [[Data Talk Student Handout]]. Facilitate a student-led discussion using the three prompts below:<br><br>> [!question] Data Talk Prompts<br>> 1. What do you **See**?<br>> 2. What do you **Notice**?<br>> 3. What do you **Wonder**?<br><br>Allow students to lead the discussion and draw initial conclusions, asking 3–4 students to share out what the map makes them wonder.                                                                                                                     | Source: Turner et al. (2016), *NPR: Why America's Schools Have a Money Problem*. Highlight how looking at one visualization immediately sparks new "Wonder" questions—illustrating why the Data Cycle is a continuous loop.                                                    |
| 2   | **Introducing the Data Cycle (20 min):** Distribute the [[Data Cycle Exploration Graphic Organizer]]. Introduce the Data Cycle as an iterative process and guide the class in ordering and defining all six stages on the graphic organizer.<br><br>Connect each stage back to the Data Talk map (e.g., researchers had to formulate a question about school spending equity, acquire district funding data, process regional cost adjustments, represent it on a choropleth map, analyze regional patterns, and communicate it—leading directly to our classroom discussion).                                                                                                                                          | Check that students clearly differentiate *Data Processing* (cleaning, organizing, and removing invalid entries) from *Data Modeling and Analysis* (interpreting trends and drawing conclusions).                                                                              |
| 3   | **Applying the Cycle: The $\$100,000$ School Spending Challenge (35 min):** Present students with the following scenario:<br><br>> [!question] School Spending Scenario<br>> An anonymous individual has donated $\$100,000$ to your school for the purpose of improving school facilities and/or programming. As data scientists, it is your job to determine how these funds should be spent.<br><br>In small groups, students complete the [[School Spending: Understanding the Data Cycle Steps Handout]], detailing specific actions for all six stages. Afterward, lead a whole-class share-out where groups compare their proposed strategies for collecting, cleaning, visualizing, and communicating the data. | **Facilitator Note:** Prompt groups to consider practical details, such as how to avoid biased survey wording in Stage 1, how to filter out joke or unrealistic responses in Stage 3, and who the target audience is in Stage 6 (e.g., principal, school board, student body). |
| 4   | **Journal Reflection: The Pizza Party Data Cycle (20 min):** Students respond to the reflection prompt below in their journals:<br><br>> [!example] Reflection Prompt<br>> Your teacher is ordering pizza for the class. How would you use the Data Cycle to determine the following:<br>> 1. What is the budget for this pizza party?<br>> 2. How much pizza does your teacher order?<br>> 3. What pizza toppings should your teacher order?<br><br>Ask 2–3 students to share how their approach moves through the stages and what follow-up questions might arise afterward.                                                                                                                                          | Use the wrap-up discussion to reinforce three core takeaways: (1) how the stages depend on one another, (2) why every study must begin with a clear question/problem, and (3) how the Data Cycle structures decision-making.                                                   |

---

## Assessment Strategies

### Journal Reflection: The Pizza Party Data Cycle

Students apply all six stages of the Data Cycle to a familiar classroom decision-making scenario, demonstrating their understanding of how each stage functions and connects to the next.

|  | *Exemplary* | *Proficient* | *Developing* |
| :---- | :---- | :---- | :---- |
| **Stage Sequencing & Accuracy** | Accurately sequences and applies all six stages of the Data Cycle in logical order with clear distinctions between processing, visualization, and analysis. | Accurately sequences and applies most stages of the Data Cycle, with minor overlap between adjacent stages (e.g., processing vs. analysis). | Omits multiple stages of the Data Cycle or places stages out of logical order. |
| **Scenario Application** | Provides concrete, realistic actions for budget, quantity, and toppings at every stage (e.g., surveying dietary restrictions, cleaning duplicates, graphing preferences). | Provides plausible actions for addressing budget, quantity, and toppings across most stages of the cycle. | Descriptions are overly general or fail to connect data actions to the pizza party decisions. |
| **Iterative Connection** | Explains how communicating the final order/results could spark new questions for future class events. | Notes that the process ends with sharing recommendations to make the order. | Does not address how findings are communicated or used to make a decision. |

---

## Some Accommodations & Extensions

**For ELL Students:** Provide vocabulary reference sheets, flashcards, or illustrated menus defining the six Data Cycle stages alongside sentence starters for the *Data Talk* ("I see...", "I notice...", "I wonder...") and the *School Spending* handout.

**For students with physical or cognitive disabilities:** Provide a pre-labeled graphic organizer for the Data Cycle stages, allow students to complete the *School Spending* or *Journal Reflection* tasks orally via verbal check-ins, or offer digital text-to-speech/speech-to-text tools.

**Extensions:**

- **Dear Data Unplugged Activity:** Have students explore personal data collection and creative data visualization using the YouCubed activity [*Dear Data*](https://www.youcubed.org/tasks/dear-data/), tracking a daily habit over a week and designing a hand-drawn visual representation.  
- **District Spending Deep Dive:** Have students look up actual per-pupil spending data for their own school division and compare it to the national average ($\$11,841$) discussed in the Data Talk.

---

> [!info]- License & Attribution
> This work is licensed under a [CC-BY-SA-NC 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). Attribute to "Virginia Department of Education 2023" and "Sara Fergus for CodeVA 2023"