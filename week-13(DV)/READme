
# Week 13: Hotel Booking Demand Analytics

## 1. Introduction

The Hotel Booking Demand Dataset contains historical reservation information from City Hotels and Resort Hotels.

This project focuses on understanding hotel reservation patterns, customer behavior, cancellations, lead time, stay duration, and Average Daily Rate (ADR).

The main purpose is to clean and analyze hotel booking data to identify factors affecting cancellations and support better hotel management decisions.

## 2. Problem Statement

High cancellation rates can affect hotel revenue, room allocation, and operational planning.

Historical booking records are analyzed to understand reservation behavior, lead times, cancellation patterns, and unusual values in the dataset.

## 3. Objectives

- Understand reservation status attributes and cancellation flags.
- Analyze lead-time distributions.
- Identify and handle missing values.
- Remove duplicate records.
- Create new features related to stay duration and guest headcounts.
- Calculate cancellation percentages.
- Compare City Hotel and Resort Hotel reservations.
- Detect outliers in lead time and ADR using the IQR method.
- Prepare a brief summary of findings.

## 4. Dataset Information

**Dataset Name:** Hotel Booking Demand Dataset

**Original File:** `hotel_bookings.csv`

**Number of Records:** 119,390

**Number of Columns:** 32

The dataset includes information about:

- Hotel type
- Reservation cancellation status
- Lead time
- Arrival date
- Weekend and weekday nights
- Adults, children, and babies
- Country
- Agent and company
- Customer type
- Average Daily Rate (ADR)
- Reservation status

## 5. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 6. Tasks Performed

### Task 1: Dataset Exploration

- Imported the Hotel Booking Demand Dataset using Pandas.
- Displayed the first and last five records.
- Identified the number of rows and columns.
- Displayed column names and data types.
- Generated descriptive statistics.
- Inspected `is_canceled` and `is_repeated_guest`.
- Analyzed the lead-time distribution.

### Task 2: Data Cleaning

- Identified missing values in all columns.
- Replaced missing values in `country`, `agent`, and `company` with `Unknown`.
- Replaced missing values in `children` with zero for guest-count calculation.
- Checked and removed duplicate records.
- Identified invalid values, including negative ADR values.
- Replaced negative ADR values with missing values before outlier analysis.

### Task 3: Feature Engineering

Created two new columns:

**1. total_stay_duration**

Calculates the total number of nights stayed.

Formula:

`total_stay_duration = stays_in_weekend_nights + stays_in_week_nights`

**2. total_guests**

Calculates the total number of guests in each reservation.

Formula:

`total_guests = adults + children + babies`

### Task 4: Reservation Analytics

- Calculated total reservations.
- Calculated canceled reservations.
- Calculated non-canceled reservations.
- Calculated the overall cancellation percentage.
- Compared cancellation percentages between City Hotel and Resort Hotel.
- Analyzed cancellation percentages across lead-time groups.
- Created visualizations to compare cancellation patterns.

Cancellation Percentage Formula:

`(Canceled Reservations / Total Reservations) * 100`

### Task 5: Outlier Detection

Used the Interquartile Range (IQR) method to identify outliers in:

- `lead_time`
- `adr`

IQR Formula:

`IQR = Q3 - Q1`

Lower Bound:

`Q1 - (1.5 * IQR)`

Upper Bound:

`Q3 + (1.5 * IQR)`

Displayed the lower and upper bounds and the number of outliers for both columns.

Outliers are retained because unusually long lead times and high ADR values may represent genuine hotel bookings. They should be investigated before deciding to remove or cap them.

## 7. Output Files

The Python program generates the following files:

| File Name | Description |
|---|---|
| `hotel_bookings_cleaned.csv` | Cleaned hotel booking dataset |
| `hotel_outlier_results.csv` | IQR outlier detection results |
| `Week13_Findings_Report.txt` | Brief analytical findings |
| `lead_time_distribution.png` | Lead-time distribution |
| `cancellation_by_hotel.png` | Cancellation by hotel type |
| `cancellation_by_lead_time.png` | Cancellation by lead-time group |
| `lead_time_outliers.png` | Lead-time box plot |
| `adr_outliers.png` | ADR box plot |

## 8. How to Run the Project

1. Install Python on your computer.
2. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn`

3. Place `hotel_bookings.csv` and `week13_hotel_booking.py` in the same folder.
4. Open the folder in VS Code.
5. Open the terminal.
6. Run the program:

   `python week13_hotel_booking.py`

7. Check the generated CSV, report, and visualization files.

## 9. Conclusion

This project explores and cleans the Hotel Booking Demand Dataset and performs reservation analytics.

It identifies cancellation patterns across hotel types, examines the relationship between lead time and cancellations, creates useful features for stay duration and guest counts, and detects outliers in lead time and ADR.

The findings can help hotel management improve reservation planning, understand cancellation behavior, and make better operational decisions.

## Author:
S.Veeramanikandan 
BCA-student
