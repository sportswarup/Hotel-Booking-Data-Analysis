# Hotel Booking Data Analysis | Python EDA

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of hotel booking data to understand booking patterns, customer preferences, cancellation behaviour, hotel performance, and revenue-related trends.

Using Python, I explored the dataset, performed data cleaning, analyzed key business questions, and created visualizations to uncover meaningful insights that can help hotels better understand their booking performance and customer behaviour.

## 🎯 Objectives

- Compare booking demand between City Hotels and Resort Hotels.
- Analyze hotel booking cancellation patterns.
- Identify guest preferences for meals and room types.
- Explore booking trends across months and years.
- Understand guest demographics and booking channels.
- Analyze customer types, market segments, and deposit preferences.
- Evaluate guest stay duration and repeated guest behaviour.
- Explore estimated room revenue, waiting time, and Average Daily Rate (ADR).

## 🛠️ Tools & Technologies

- **Python**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Interactive analysis

## 📊 Analysis Performed

### 1. Data Exploration & Cleaning
- Examined dataset structure, data types, and summary statistics.
- Identified missing values across different columns.
- Checked and removed duplicate records.
- Created additional variables such as total nights stayed and estimated revenue.

### 2. Booking & Cancellation Analysis
- Compared City Hotel and Resort Hotel booking volumes.
- Analyzed booking cancellation percentages.
- Examined yearly and monthly booking trends.
- Identified the most frequently used distribution channels.

### 3. Customer Preference Analysis
- Analyzed preferred meal types.
- Compared reserved and assigned room types.
- Identified customer types and market segments with the highest bookings.
- Explored deposit preferences and guest origin countries.

### 4. Guest Behaviour Analysis
- Analyzed the percentage of repeated guests.
- Compared repeated guest bookings across hotel types.
- Evaluated guest stay duration and waiting time.

### 5. Revenue & Pricing Analysis
- Estimated room revenue for completed bookings.
- Compared estimated revenue across hotel types.
- Analyzed monthly Average Daily Rate (ADR).
- Compared ADR across distribution channels.

## 📈 Key Insights

- City Hotels received a higher number of bookings than Resort Hotels.
- Most bookings were not cancelled, although cancellations represented a notable share of total bookings.
- Bed & Breakfast (BB) was the most preferred meal option.
- August recorded the highest number of bookings for both hotel types.
- Portugal was identified as the leading guest-origin country in the analysis.
- Travel Agents/Tour Operators (TA/TO) were the most commonly used distribution channel.
- Room Type A was the most frequently reserved and assigned room type.
- A small proportion of guests were repeated guests.
- Transient customers contributed the highest number of bookings.
- Online TA was the leading market segment by booking volume.
- No Deposit was the most common deposit type.
- The average guest stay was approximately four nights.
- City Hotels generated higher estimated room revenue than Resort Hotels.
- City Hotels had a higher average waiting time.
- Resort Hotels had a higher repeated-guest percentage relative to their total bookings.
- August recorded the highest average ADR, indicating seasonal variation in room pricing.
- GDS had the highest average ADR among the distribution channels analyzed.

## 📁 Repository Structure

```text
hotel-booking-data-analysis/
│
├── Hotel_Booking_Analysis.ipynb
├── README.md
│
└── data/
    └── hotel_bookings.csv
```

## ▶️ How to Run This Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the notebook using Jupyter Notebook or JupyterLab.
4. Ensure the dataset is available inside the `data/` folder.
5. Run the notebook cells sequentially.

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

## 📂 Dataset

The project uses hotel booking data containing information about booking status, hotel type, guest demographics, arrival dates, room types, distribution channels, stay duration, pricing, and other booking-related attributes.

Dataset source and usage terms should be included here.

## 💡 Conclusion

This analysis helped uncover trends in hotel demand, customer preferences, cancellations, booking channels, guest behaviour, and pricing. The findings demonstrate how exploratory data analysis can transform raw booking data into useful business insights that support data-driven decision-making in the hospitality industry.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Role:** Data Analyst – Portfolio Project
