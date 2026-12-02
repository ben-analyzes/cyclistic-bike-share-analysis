# Cyclistic Bike-Share Analysis

**Google Data Analytics Capstone Project**

An analysis of 12 months of Cyclistic bike-share data to understand differences in usage patterns between casual riders and annual members, and identify opportunities to increase annual memberships.

---

## Project Overview

Cyclistic is a fictional bike-share company used in the Google Data Analytics Capstone case study.

The company wants to understand how casual riders and annual members use its bike-share service differently. These insights can help the marketing team develop strategies to encourage casual riders to become annual members.

This project follows the Google Data Analytics case-study process, applying data preparation, cleaning, analysis, visualization, and business recommendations to a year of trip data.

## Business Task

The primary business question is:

**How do annual members and casual riders use Cyclistic bikes differently, and how can these differences inform marketing strategies to convert casual riders into annual members?**

The analysis focuses on differences in:

- Ride duration
- Weekly and daily usage patterns
- Seasonal riding activity
- Bike-type preferences

## Data and Tools

**Dataset:** 12 months of Cyclistic trip data, covering November 2025 through October 2026.

**Tools and technologies:**
- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- Visual Studio Code
- GitHub

## Data Preparation and Cleaning

The monthly datasets were inspected, standardized, cleaned, and combined into one full-year dataset.

Key preparation and data-quality activities included:

- Standardizing column names and data types.
- Converting timestamps and calculating ride durations.
- Investigating missing station information and unusual ride durations.
- Identifying and investigating duplicate ride IDs.
- Evaluating sub-minute rides and other potential data-quality issues.
- Applying consistent cleaning rules across the monthly datasets.
- Validating the combined dataset before analysis.

The final combined dataset contained approximately **6.29 million rides**.

Detailed methodology, investigations, and validation results are documented in the Jupyter Notebook.

## Analysis and Visualizations

Four visualizations were developed to compare casual riders and annual members.

### 1. Monthly Ride Volume

![Monthly Ride Volume by Rider Type](./Visualizations/Monthly%20Ride%20Volume%20by%20Rider%20Type.png)

### 2. Weekly Usage Patterns

![Weekly Ride Distribution by Rider Type](./Visualizations/Weekly%20Ride%20Distribution%20by%20Rider%20Type.png)

### 3. Ride Duration

![Mean and Median Ride Duration by Rider Type](./Visualizations/Mean%20and%20Median%20Ride%20Duration%20by%20Rider%20Type.png)

### 4. Bike-Type Preferences

![Bike-Type Preferences by Rider Type](./Visualizations/Bike-Type%20Preferences%20by%20Rider%20Type.png)

## Key Findings

The analysis revealed several important differences between casual riders and annual members:

1. **Ride duration:** Casual riders take longer rides on average, with a mean duration of 20.12 minutes compared with 12.27 minutes for annual members.

2. **Weekly usage:** Casual riders demonstrate stronger weekend usage patterns, while annual members show more consistent weekday activity.

3. **Daily activity:** Both groups experience their highest ride-start activity at approximately 5 PM, while annual members demonstrate stronger morning activity.

4. **Seasonal patterns:** Both groups experience increased activity during warmer months, but casual riders demonstrate a stronger seasonal pattern.

5. **Bike preferences:** Both groups favor electric bikes, although electric bikes account for a higher proportion of casual riders' trips.

## Business Recommendations

Based on these findings, three marketing strategies are recommended:

### 1. Target Weekend Riders

Develop targeted marketing campaigns aimed at casual riders who frequently use Cyclistic on weekends. Highlight the potential value and convenience of annual membership for recurring weekend riders.

### 2. Launch Seasonal Membership Campaigns

Promote annual memberships during warmer months, when casual ridership is higher. Encourage seasonal riders to consider the benefits of maintaining access to Cyclistic throughout the year.

### 3. Promote Electric-Bike Membership Benefits

Evaluate how electric-bike preferences can inform membership marketing. Clearly communicate the availability, pricing, and membership benefits associated with electric-bike usage.

## Conclusion

The analysis demonstrates that casual riders and annual members have distinct usage patterns.

Casual riders tend to take longer rides and show stronger weekend and seasonal activity, while annual members demonstrate more consistent weekday usage.

These differences provide Cyclistic with opportunities to develop targeted marketing strategies that address casual riders' existing behaviors and encourage annual membership adoption.

## Future Analysis

Additional information about membership conversions, customer usage history, pricing, revenue, and customer feedback could help Cyclistic better understand what motivates casual riders to become annual members.

## Project Notebook

The complete analysis, including data preparation, cleaning decisions, exploratory analysis, visualizations, findings, and recommendations, is available in:

[**View the Cyclistic Analysis Notebook**](cyclistic_analysis.ipynb)

---

*This project was completed as part of the Google Data Analytics Professional Certificate capstone case study.*
