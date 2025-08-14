COVID-19 Data Analysis 📊
📌 Project Overview

This project explores global COVID-19 trends using a pre-downloaded dataset from Our World in Data.
The analysis includes data cleaning, exploratory data analysis (EDA), and visualization of key indicators such as:

Confirmed COVID-19 cases

Death counts and death rates

Vaccination progress

Country-level comparisons

The goal is to present clear insights through visuals and narrative explanations in a well-documented Jupyter Notebook.

📂 Dataset

Source: Our World in Data – COVID-19 dataset

File format: .csv

Data includes:

Country and date

Total cases, new cases

Total deaths, new deaths

Total vaccinations, people vaccinated, vaccination rate

Population

🚀 Features

Load COVID-19 data from a local CSV file (no internet download required)

Clean missing values and filter relevant data

Perform EDA with pandas and matplotlib/seaborn

Create visualizations for:

Trends over time

Country comparisons

Vaccination progress

Calculate:

Death rates

Vaccination coverage

Present findings in a narrative + visual format

🛠 Technologies Used

Python (3.x)

Jupyter Notebook

pandas – Data manipulation

matplotlib & seaborn – Data visualization

numpy – Numerical computations

📜 Usage

Clone this repository

git clone https://github.com/your-username/covid19-analysis.git
cd covid19-analysis


Place your COVID-19 CSV file (e.g., covid_data.csv) in the project folder.

Install dependencies:

pip install pandas matplotlib seaborn numpy


Open the Jupyter Notebook:

jupyter notebook


Run the notebook step by step to explore the analysis.

🎯 Optional Stretch Goals

Allow user input for country and date range selection

Build an interactive dashboard with Streamlit or Dash

Include hospitalization or ICU data if available

📈 Example Insights

Global Trends: COVID-19 cases peaked during multiple waves with varying intensity.

Death Rates: Significant differences between countries, influenced by healthcare infrastructure.

Vaccination Coverage: High-income countries reached >70% vaccination earlier than low-income ones.

👩‍💻 Author

Firehiwot Kebede – Computer Engineer & AI Researcher
📧 Email: [your-email@example.com]
