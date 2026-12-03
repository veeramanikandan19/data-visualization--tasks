
# Week 11: Automobile Data Understanding, Cleaning & Technical Preparation

## 1. Introduction

The Automobile Dataset contains technical specifications, engine characteristics, fuel consumption details, and pricing information about different automobile models.

This project focuses on understanding, cleaning, and preparing automobile data using Python libraries such as Pandas and NumPy.

## 2. Objectives

1. Understand the structure of the Automobile Dataset.
2. Identify missing values and invalid character markers.
3. Replace non-standard missing values with NaN.
4. Handle missing numerical values using category-wise medians.
5. Convert technical specification columns into numerical data types.
6. Create new features such as power-to-weight ratio and combined MPG.
7. Generate statistical summaries based on body styles and engine locations.
8. Validate and export the cleaned dataset.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 4. Dataset Information

Dataset Name: Automobile_data.csv

Number of Rows: 205

Number of Columns: 26

The dataset contains automobile details such as:

- Make
- Fuel Type
- Body Style
- Engine Size
- Horsepower
- Peak RPM
- Curb Weight
- City MPG
- Highway MPG
- Price

## 5. Tasks Performed

### Task 1: Import Libraries and Load Dataset
Imported the required Python libraries and loaded the Automobile Dataset using Pandas.

Displayed the first five records, last five records, dataset dimensions, and column names.

### Task 2: Understand Dataset Structure
Used `df.info()` and `df.describe()` to examine column data types, non-null values, and statistical information.

### Task 3: Detect and Replace Non-Standard Missing Values
Identified the `?` symbol representing missing information and replaced it with NumPy NaN values.

Calculated missing values in each column.

### Task 4: Handle Missing Values Using Category Medians
Handled missing values in horsepower, peak-rpm, bore, stroke, and price using category-wise median imputation.

Used the overall column median as a fallback.

### Task 5: Convert Columns into Numerical Data Types
Converted the following columns into appropriate numerical formats:

- Horsepower – Integer
- Peak RPM – Float
- Price – Float
- Bore – Float
- Stroke – Float

### Task 6: Feature Engineering – Power-to-Weight Ratio

Created a new column named `power_to_weight_ratio`.

Formula:

Power-to-Weight Ratio = (Horsepower / Curb Weight) × 1000

This feature helps compare the relative engine power of different vehicles.

### Task 7: Feature Engineering – Combined Fuel Consumption

Created a new column named `combined_mpg`.

Formula:

Combined MPG = (City MPG + Highway MPG) / 2

This feature represents the average fuel efficiency of an automobile.

### Task 8: Statistical Summary Across Body Styles

Grouped automobiles based on body style and calculated:

- Average Horsepower
- Average Engine Size
- Average Curb Weight
- Average Price
- Average Combined MPG

### Task 9: Statistical Summary Across Engine Locations

Grouped automobiles based on engine location and calculated:

- Average Horsepower
- Average Engine Size
- Average Curb Weight
- Average Price

Compared front-engine and rear-engine vehicles.

### Task 10: Final Data Validation and Export

Performed final validation by checking:

- Remaining missing values
- Numerical data types
- Duplicate records
- Newly created features
- Final dataset structure

Exported the cleaned dataset as `automobile_cleaned.csv`.

## 6. Output

The project generates the following cleaned dataset:

`automobile_cleaned.csv`

The output contains the original automobile attributes along with two additional features:

1. power_to_weight_ratio
2. combined_mpg

## 7. How to Run the Project

### Step 1: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### Step 2: Keep the Files Together

- Automobile_data.csv
- week11_automobile.py
- README.md

### Step 3: Run the Python Program

```bash
python week11_automobile.py
```

### Step 4: Check the Output

After successful execution, the cleaned dataset will be saved as:

`automobile_cleaned.csv`

## 8. Conclusion

This project successfully demonstrates automobile data understanding, data cleaning, missing-value handling, numerical data conversion, feature engineering, and statistical analysis using Python.

The cleaned automobile dataset is ready for further analysis and data visualization in Week 11.
