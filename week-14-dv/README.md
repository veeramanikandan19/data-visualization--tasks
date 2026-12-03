
# Week 14: Hotel Booking Visualization, Revenue Management & Hospitality Insights

## 1. Introduction

The Hotel Booking Demand Dataset contains historical reservation information from City Hotels and Resort Hotels.

This project uses the preprocessed dataset from Week 13 to visualize booking demand, cancellation patterns, monthly arrival trends, Average Daily Rate (ADR), and lead-time distributions.

The main purpose is to support hotel management in improving pricing strategies, reducing cancellation risks, and planning seasonal demand.

## 2. Problem Statement

Hotel management requires visual analytics to optimize pricing strategies, reduce cancellation risks, and plan for seasonal demand fluctuations.

This project analyzes historical hotel booking data and presents meaningful visualizations to support revenue management decisions.

## 3. Objectives

- Compare booking demand and cancellation patterns between City Hotels and Resort Hotels.
- Analyze the relationship between booking lead time and cancellation rates.
- Visualize monthly arrival trends.
- Analyze monthly ADR fluctuations.
- Identify peak and low-demand seasons.
- Develop actionable recommendations for hotel management.

## 4. Dataset Information

**Dataset Name:** Hotel Booking Demand Dataset

**Original Dataset:** `hotel_bookings.csv`

**Preprocessed Dataset:** `hotel_bookings_cleaned.csv`

The dataset contains reservation information such as:

- Hotel type
- Cancellation status
- Lead time
- Arrival year
- Arrival month
- Market segment
- Average Daily Rate (ADR)
- Guest information
- Reservation status

The program uses the Week 13 cleaned dataset. If it is unavailable, it can load the original dataset and apply basic preprocessing.

## 5. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 6. Tasks Performed

### Task 1: Comparative Cancellation Analysis

- Calculated cancellation percentages for different market segments.
- Compared cancellation behavior between City Hotel and Resort Hotel.
- Identified the market segment with the highest cancellation percentage.
- Created comparative bar charts.
- Interpreted differences in cancellation patterns.

### Task 2: Monthly Arrival Trends

- Organized arrival records chronologically using arrival year and month.
- Analyzed monthly non-canceled reservations as actual arrivals.
- Compared monthly arrival patterns across hotel types.
- Created monthly arrival trend line charts.
- Identified peak and low-demand months.

### Task 3: Average Daily Rate (ADR) Analysis

- Calculated monthly average ADR.
- Compared ADR trends between City Hotel and Resort Hotel.
- Created monthly ADR line charts.
- Identified months with the highest and lowest ADR.
- Examined seasonal pricing fluctuations.

### Task 4: Lead Time Distribution

- Compared lead-time distributions for canceled and non-canceled reservations.
- Calculated median lead time for both categories.
- Created a box plot to identify outliers.
- Interpreted the relationship between advance booking and cancellation behavior.

### Task 5: Revenue Management Insights

Prepared recommendations for hotel management regarding:

1. Cancellation risk reduction.
2. Pricing optimization during peak and off-peak seasons.
3. Reservation management and room allocation.
4. Overbooking protection strategies.
5. Customer booking behavior and advance reservations.

## 7. Visualizations and Output Files

The Python program generates the following charts:

| File Name | Description |
|---|---|
| `task1_market_segment_cancellation.png` | Cancellation percentage by market segment and hotel |
| `task1_hotel_cancellation.png` | Cancellation comparison between hotel types |
| `task2_monthly_arrival_trends.png` | Monthly arrival trends |
| `task3_monthly_adr_trends.png` | Monthly ADR fluctuations |
| `task4_lead_time_boxplot.png` | Lead-time distribution by cancellation status |

Additional CSV analysis files:

- `market_segment_cancellation.csv`
- `hotel_cancellation_summary.csv`
- `monthly_arrival_summary.csv`
- `monthly_adr_summary.csv`
- `lead_time_summary.csv`

Final report:

- `Week14_Executive_Revenue_Management_Report.txt`

## 8. How to Run the Project

1. Install Python on your computer.
2. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn`

3. Place `hotel_bookings_cleaned.csv` from Week 13 in the Week 14 folder.
4. Place `week14_hotel_booking.py` in the same folder.
5. Open the folder in VS Code.
6. Open the terminal.
7. Run the program:

   `python week14_hotel_booking.py`

8. Check the generated charts, CSV files, and executive report.

**Note:** If the Week 13 cleaned dataset is not available, place the original `hotel_bookings.csv` in the folder instead.

## 9. Conclusion

This project uses visual analytics to understand hotel booking demand, cancellation behavior, seasonal arrival patterns, ADR fluctuations, and advance reservation trends.

The visualizations help identify high-cancellation market segments, peak and low-demand months, pricing changes, and differences in lead time.

The final executive report provides actionable recommendations to improve pricing optimization, cancellation management, room allocation, and overall hotel revenue management.

## Author-
S.Veeramanikandan
