# Netflix User Engagement & Inactivity Analysis (Power BI)


## Project Overview

This Power BI project analyzes Netflix user data to understand user demographics, subscription behavior, content consumption patterns, and inactivity risk.
The dashboard is designed to help identify engagement trends and potential churn signals across different user segments.

## Objectives

- Analyze user distribution across age groups.

- Compare watch time across subscription types.

- Evaluate user engagement levels.

- Identify inactive and at-risk users.

- Present insights through interactive Power BI dashboards.

## Dataset

Source: Netflix user dataset (simulated / Kaggle-based)

Key fields include:

- User ID

- Age 

- Subscription Type

- Watch Time (Hours)

- Last Login Date

## Tools & Technologies

- Power BI Desktop

- DAX

- Data modeling & visualization

## step 1

## Data Cleaning & Preparation

All data cleaning was performed inside Power BI, including:

- Handling null and inconsistent values.

- Created calculated column (age groups).

- Ensuring correct data types.

- Preparing data for analysis and visualization.

![Image](https://github.com/user-attachments/assets/ac139d60-6a54-40e2-892d-a933bcec653f)

## step 2

## DAX measures and columns

- Total Users
- Active User
- High Engagement User
- Low Engagement User
- % Premium User
- % Inactive user
- % High Engagement User
- % Low Engagement User
- Dormant User
- Avg Watch Time
- Total Watch Time
- Underutilised Premium Users
- Days Since Last Login column was also created.

some snaps of dax:

![Image](https://github.com/user-attachments/assets/bd638b2c-d279-4be8-a234-28494679ba6c)

![Image](https://github.com/user-attachments/assets/6f4691f0-ee77-484f-8b42-50dd9cf29bd8)

![Image](https://github.com/user-attachments/assets/fbbde3a5-5e3d-4453-b3ed-04481b24eb17)


## step 3

## Dashboards & Insights

A five page report was created using above created dax measures and column.

### page1: Netflix User Overview

- Total users by age group.

- Overall user distribution.

- High-level engagement metrics.

### page2: Subscription & Content Insights

- Watch time by subscription type and age group.

- Dormant Users by age.

### page3: Engagement & Inactivity Analysis

- Users by Subscription.

- Watch time by favourite genre.

### page4: User Risk & Retention Signals

 - At risk users by age group.
 - At risk users by subscription type.

 

### page5: User Demographics 

- Watch time contribution by subscription tier.

snaps of dashboard:

![Image](https://github.com/user-attachments/assets/393d755d-719d-4b02-8029-958f217b391a)

![Image](https://github.com/user-attachments/assets/1f3b5e32-6aeb-4e8b-b427-eb12310e638b)

![Image](https://github.com/user-attachments/assets/436f18a4-976d-4d4f-8f9d-734e3bbda051)

![Image](https://github.com/user-attachments/assets/d2e306fc-2e6b-4ad5-b523-36c81997e4bf)

![Image](https://github.com/user-attachments/assets/da20ef14-8d3c-4cd1-ac6a-71b2bd20560a)
 

##  Key Insights

- Adult users form the largest share of the platform.

- Premium users contribute the highest overall watch time.

- Inactivity is more prominent among low-engagement segments.

- Subscription type influences viewing behavior significantly.

 
