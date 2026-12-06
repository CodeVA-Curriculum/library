________________
## Essential Question

> _"What is going on in our relationship to the Internet?"_

In this lab, you and your partner will act as data scientists to investigate how people in your classroom or school community use screens and digital devices. You will design a short survey, collect responses in a structured **multivariate table**, and analyze your dataset in Python using `pandas`.

## Part 1: Designing Your Survey

A good data science survey produces **clean, standardized data** that can be easily organized into rows (**cases/respondents**) and columns (**attributes/variables**).

### Survey Requirements

1. **Length:** Write **4 to 5 focused questions** (no more than 5 so you can collect responses quickly).
    
2. **Mix of Data Types:** Include at least **two categorical questions** (fixed choices) and at least **one numerical question** (a number).
    
3. **Standardized Units:** If asking for a number (like hours or notifications), specify the exact unit and ask for a single number—_not_ a range or text like `"about 3 or 4 hrs"`.
    
4. **Ethics & Privacy:** Keep your survey **100% anonymous**. Do not collect names, emails, or sensitive personal information.
    

### Example Survey Questions

|   |   |   |
|---|---|---|
|**Question Type**|**Example Question**|**Standardized Response Format**|
|**Categorical**|What is your primary device for recreational screen time?|`Phone`, `Laptop/Desktop`, `Tablet`, `TV/Gaming Console`|
|**Categorical**|Do you keep your phone in your bedroom while sleeping?|`Yes`, `No`|
|**Categorical**|Which app category takes up most of your daily screen time?|`Social Media`, `Video/Streaming`, `Gaming`, `Messaging`, `Other`|
|**Numerical**|On average, how many **hours** per day do you spend on screens outside of schoolwork?|Single number (e.g., `3.5`)|
|**Numerical**|Approximately how many app notifications do you receive per day?|Single whole number (e.g., `45`)|

### Draft Your Survey Questions

Write your 4–5 survey questions below, identify whether each attribute is **Categorical** or **Numerical**, and list the exact response options or units.

|                                          |                                        |                |                                   |
| ---------------------------------------- | -------------------------------------- | -------------- | --------------------------------- |
| **Attribute Name (Short Column Header)** | **Survey Question**                    | **Data Type ** | **Standardized Options or Units** |
| **1.** `respondent_id`                   | _(Assigned automatically: 1, 2, 3...)_ | Qualitative    | Whole number (`1` to `10`)        |
| **2.**                                   |                                        |                |                                   |
| **3.**                                   |                                        |                |                                   |
| **4.**                                   |                                        |                |                                   |
| **5.**                                   |                                        |                |                                   |
| **6.** _(Optional)_                      |                                        |                |                                   |

> **Teacher Check-In:** Have your teacher initial here before collecting responses: __________

## Part 2: Collecting & Structuring Your Data

Administer your survey to **8 to 10 classmates** (or enter responses into your shared class Google Form / spreadsheet). Record each person's answers as a **single row (case)** in the table below.

_Remember:_ Write short, consistent column headers in the top row (e.g., `primary_device`, `daily_hours`, `top_app`, `bedtime_phone`) so they translate cleanly into a CSV file for Python!

|                   |                          |                          |                          |                          |                          |
| ----------------- | ------------------------ | ------------------------ | ------------------------ | ------------------------ | ------------------------ |
| **respondent_id** | **Col 2: _____________** | **Col 3: _____________** | **Col 4: _____________** | **Col 5: _____________** | **Col 6: _____________** |
| **1**             |                          |                          |                          |                          |                          |
| **2**             |                          |                          |                          |                          |                          |
| **3**             |                          |                          |                          |                          |                          |
| **4**             |                          |                          |                          |                          |                          |
| **5**             |                          |                          |                          |                          |                          |
| **6**             |                          |                          |                          |                          |                          |
| **7**             |                          |                          |                          |                          |                          |
| **8**             |                          |                          |                          |                          |                          |
| **9**             |                          |                          |                          |                          |                          |
| **10**            |                          |                          |                          |                          |                          |

## Part 3: Preparing Your CSV for Python

Before opening the **3.1 Screen Time Survey Lab Starter Notebook**, check your spreadsheet or CSV file for these common errors:

- [ ] **No spaces or special symbols in column headers** (use `snake_case` like `daily_hours` instead of `How many hours do you spend?`).
    
- [ ] **Consistent capitalization** in categorical responses (`Phone` every time, not `phone` and `PHONE`).
    
- [ ] **Numbers only in numerical columns** (`3.5` instead of `3.5 hours`).
    
- [ ] File saved as **`screen_time_survey.csv`** in the same folder as your Jupyter Notebook.