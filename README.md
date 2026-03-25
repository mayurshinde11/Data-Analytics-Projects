# Data-Analytics-Projects
This repository represents the Data Analytics Projects completed by me
Objectives
• To assess the data and prepare a fresh dataset for training and prediction
• To plot a bar graph to identify the relationship between two variables
• To visualize the major types of complaints in each city
Prerequisites
• Basics of Python
• Application of Python libraries in data science
• Perform analysis on a dataset
• Knowledge of DataFrame
• Train and perform prediction on a dataset
Industry Relevance
Basics of Python: It is used for web development, data science, data analysis, and machine learning and in startups and
the finance industry.
Application of Python libraries in data science: Python's large library ecosystem makes it possible to perform a wide
range of functions, particularly in data science and machine learning.
Perform analysis on a dataset: Data analysis refers to the process of manipulating raw data to uncover useful insights and
draw conclusions.
Knowledge of DataFrame: DataFrames are one of the most common data structures used in modern data analytics as
they are a flexible and intuitive way of storing and working with data.
Train and perform prediction on a dataset: The initial dataset used to train machine learning algorithms is known as
training data. This data is used by models to develop and improve their rules.
Problem Statement
You've been asked to analyze data on service request (311) calls from New York City. You've also been asked to utilize
data wrangling techniques to understand the patterns in the data and visualize the major types of complaints.

Tasks to Perform
1. Understand the dataset:
1.1Import the dataset
1.2Visualize the dataset
1.3Print the columns of the DataFrame
1.4Identify the shape of the dataset
1.5 Identify the variables with null values
2. Perform basic data exploratory analysis:
2.1Draw a frequency plot to show the number of null values in each column of the DataFrame
2.2Missing value treatment
2.2.1Remove the records whose Closed Date values are null
2.3Analyze the date column, and remove entries that have an incorrect timeline
2.3.1Calculate the time elapsed in closed and creation date
2.3.2Convert the calculated date to seconds to get a better representation
2.3.3View the descriptive statistics for the newly created column
2.3.4Check the number of null values in the Complaint_Type and City columns
2.3.5Impute the NA value with Unknown City
2.3.6Draw a frequency plot for the complaints in each city
2.3.7Create a scatter and hexbin plot of the concentration of complaints across Brooklyn
3. Find major types of complaints:
3.1Plot a bar graph to show the types of complaints
3.2Check the frequency of various types of complaints for New York City
3.3Find the top 10 complaint types
3.4Display the various types of complaints in each city
3.5Create a DataFrame, df_new, which contains cities as columns and complaint types in rows
4. Visualize the major types of complaints in each city
4.1Draw another chart that shows the types of complaints in each city in a single chart, where different colors show the
different types of complaints
4.2Sort the complaint types based on the average Request_Closing_Timegrouping them for different locations
5. See whether the average response time across different complaint types is similar (overall)
5.1Visualize the average of Request_Closing_Time
6. Identify the significant variables by performing statistical analysis using p-values
7. Perform a Kruskal-WallisH test
7.1Fail to reject H0: All sample distributions are equal
7.2Reject H0: One or more sample distributions are not equal
8.Present your observations

Project Outcome
• The project aims to help you work with the dataset and performing analysis.
• In this project, you will assess the data and prepare a fresh dataset for training and prediction.
• You will plot a bar graph to identify the relationship between two variables.
• You will also visualize the major types of complaints in each city.
