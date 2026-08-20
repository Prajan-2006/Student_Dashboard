# Student Dashboard

##  Introduction

**Student Dashboard** is an interactive web-based student analytics application developed using **HTML, CSS, and JavaScript**. The project provides a centralized interface to view student information, analyze academic performance, study attendance patterns, and generate data-driven insights.

The dashboard combines student data visualization, descriptive analysis, forecasting, and predictive analysis into a single web application.

##  How to Run the Project

1. Download or clone this repository.
2. Open the project folder in **Visual Studio Code**.
3. Make sure the `index.html`, `style.css`, `script.js`, and `datasets` folder are present.
4. Right-click on `index.html`.
5. Select **Open with Live Server**.

###  Important

This project is designed to run through a **local web server**.

**VS Code Live Server is recommended for running the project locally.**

Do **not** open `index.html` directly using `file://`, as some JavaScript functionality and dataset loading may not work correctly when the project is opened directly from the file system.

##  Project Features

###  Dashboard

The **Dashboard** provides an overall view of the student data with important statistics, summaries, charts, and analytical insights.

It helps users quickly understand the overall student performance and related information.

###  Attendance

The **Attendance** tab focuses on student attendance information and provides visual insights into attendance patterns.

Users can analyze attendance levels and understand how attendance relates to student performance.

###  Performance

The **Performance** tab provides analysis of academic performance using factors such as total scores, grades, study hours, attendance, and class participation.

It helps identify patterns and relationships between different student factors and academic outcomes.

###  AI Assistant

The AI Assistant section is currently under development and is not fully functional yet. The interface is included as part of the project, with planned features for data cleaning, EDA (Exploratory Data Analysis), and prediction.

It includes:

* **Data Cleaning** — Helps inspect and prepare the uploaded dataset for analysis.
* **EDA (Exploratory Data Analysis)** — Provides descriptive analysis and visual exploration of the data.
* **Prediction** — Uses the available student data to generate predictive insights.

###  Report

The **Report** tab allows users to import their own **CSV files directly into the website** from the datasets/data section and use the imported data for analysis and reporting.

This makes the dashboard more flexible and allows different student datasets to be explored without changing the main application.

##  Dataset

The `datasets` folder contains different datasets that can be used with the web application.

The included **Students Dataset** contains **999 student records** with the following attributes:

| Column                    | Description                          |
| ------------------------- | ------------------------------------ |
| `student_id`              | Unique student identification number |
| `weekly_self_study_hours` | Weekly hours spent on self-study     |
| `attendance_percentage`   | Student attendance percentage        |
| `class_participation`     | Class participation score            |
| `total_score`             | Overall student score                |
| `grade`                   | Student grade                        |
| `sex`                     | Student sex                          |
| `age`                     | Student age                          |
| `address`                 | Student address category             |
| `feespaid`                | Fee payment status                   |

Additional CSV datasets can also be used by importing them through the application's data/report functionality in report sidebar tab.

##  Purpose of the Project

The main purpose of this project is to provide a simple and interactive platform for **student data analysis and forecasting**.

The application supports different types of analysis, including:

* **Descriptive Analysis** — Understanding and summarizing existing student data.
* **Diagnostic Analysis** — Exploring relationships and possible factors affecting student performance.
* **Predictive Analysis** — Using available data to predict possible outcomes and performance.
* **Forecasting Analysis** — Identifying trends and estimating future patterns based on the available data.

The project demonstrates how web technologies and data analytics can be combined to create an interactive student analytics platform.

##  Project Preview

###  Dashboard Tab Preview

<img width="1846" height="908" alt="image" src="https://github.com/user-attachments/assets/93ab28dd-3830-4c68-89dc-bb7e96845095" />
<img width="1845" height="907" alt="image" src="https://github.com/user-attachments/assets/28bce938-c187-4c31-8e5b-ccb2dc0c78b1" />

###  Attendance Tab Preview

<img width="1839" height="909" alt="image" src="https://github.com/user-attachments/assets/c6f9a33a-6e11-4493-b559-24c3a8f4553a" />
<img width="1846" height="912" alt="image" src="https://github.com/user-attachments/assets/7288d977-a8f9-4fe6-9340-d77e79f90d47" />

###  Performance Tab Preview

<img width="1838" height="909" alt="image" src="https://github.com/user-attachments/assets/bcd47220-c42c-4984-87ea-401f17044f51" />
<img width="1839" height="911" alt="image" src="https://github.com/user-attachments/assets/e8b80afa-cb28-4a6f-89af-71672de11a73" />

###  Students Tab Preview

<img width="1836" height="902" alt="image" src="https://github.com/user-attachments/assets/e244ac66-71c4-43f3-be15-d2c06d040b8d" />

###  Reports Tab Preview

<img width="1862" height="916" alt="image" src="https://github.com/user-attachments/assets/6b3d25b1-285d-4777-b85f-4b404e7e8c88" />

###  AI Analyst Tab Preview

<img width="1839" height="911" alt="image" src="https://github.com/user-attachments/assets/49b3cd33-d325-434b-96d9-3cb2fc78ea5f" />
<img width="1845" height="908" alt="image" src="https://github.com/user-attachments/assets/3ceda95d-91d1-428e-b471-88d5a5579797" />

##  GitHub Pages

This project can be deployed using **GitHub Pages** to make the Student Dashboard available online.

Once deployed through GitHub Pages, users can access the application directly through a web browser without running VS Code Live Server.

For local development and testing, **Live Server is recommended**.

##  Author

**Prajan-2006**

GitHub: **Prajan-2006**
