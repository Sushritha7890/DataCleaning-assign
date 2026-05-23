Student Performance Data Cleaning using Pandas:

This project demonstrates how to clean and preprocess a dataset using Python and the Pandas library.  
The dataset used is 'StudentsPerformance.csv'.

 Project Objective:

The main goal of this project is to perform data cleaning operations such as:

- Cleaning column names
- Handling missing values
- Removing duplicate rows
- Standardizing text data
- Filtering invalid values
- Removing outliers
- Saving the cleaned dataset

 Dataset

Dataset used:
'StudentsPerformance.csv'

The dataset contains student exam scores and demographic details.

Technologies Used:

- Python
- Pandas

 
 Steps Performed in Data Cleaning
1. Load Dataset

The dataset is loaded using Pandas.

df = pd.read_csv("StudentsPerformance.csv")

2. Clean Column Names

Column names are converted to lowercase and spaces are replaced with underscores.

3. Handle Missing Values
   
Numerical columns → filled with mean
Categorical columns → filled with mode

4. Remove Duplicate Rows

Duplicate records are identified and removed.

5. Standardize Text Data

Text columns are converted to lowercase and extra spaces are removed.

6. Remove Invalid Values

Invalid student scores below 0 or above 100 are removed.

7. Handle Outliers

Outliers are removed using the IQR (Interquartile Range) method.

8. Save Cleaned Data

The cleaned dataset is saved as:

'StudentsPerformance_Cleaned.csv'


