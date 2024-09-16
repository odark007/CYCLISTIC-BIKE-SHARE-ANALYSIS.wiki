# Welcome to the CYCLISTIC-BIKE-SHARE-ANALYSIS wiki!

Author: Godwin France 


Junior Data Analyst


Date: 18th September 2024


***

## Scenario


Cyclistic, a bike-share company in Chicago, is seeking to expand its number of annual members as they are more profitable than casual riders. The company offers a variety of bike types (including traditional, reclining, hand tricycles, and cargo bikes) and has 5,800+ bikes and 600+ docking stations across the city. The marketing team, led by Director Lily Moreno, wants to create a targeted marketing strategy aimed at converting casual riders (who use single-ride or day passes) into annual members.

As a junior analyst on the Cyclistic marketing analytics team, I was tasked with answering the key question: How do annual members and casual riders use Cyclistic bikes differently? The insights derived from this question will help inform the new marketing strategy to boost membership rates.
***


### _The Six-Step Data Analysis Process_

* [Ask](https://github.com/odark007/CYCLISTIC-BIKE-SHARE-ANALYSIS/wiki/_new#1-ask) ❓




* [Prepare](https://github.com/odark007/CYCLISTIC-BIKE-SHARE-ANALYSIS/wiki/_new#2-prepare) 💻


* Process 🛠 


* Analyze 📊


* Share 📋


* Act 🧗‍♀️

***


## 1. Ask

How do annual members and casual riders use Cyclistic bikes differently?
The business task was to determine behavioral differences between casual riders and annual members. This would help the marketing team design campaigns that target casual riders and encourage them to switch to annual memberships.

Key Stakeholders:

* Cyclistic marketing analytics team
* Lily Moreno, Director of Marketing
* Cyclistic executive team
***
## **2. Prepare**

**Guiding Questions:**

Where is the data located?


How is the data organized?


Are there issues with bias or credibility in this data?


I sourced Cyclistic’s historical bike trip data, which included variables such as ride duration, start and end times, bike type (classic, electric, or assistive), station location, and rider type (casual or member). The data was stored as CSV files, covering a period of twelve months, offering insights into user behavior patterns. I used the [2022 data](https://divvy-tripdata.s3.amazonaws.com/index.html)

Data Preparation Tasks:

I downloaded and reviewed the data to ensure completeness.
The data was structured by trip attributes such as start/end times, bike types, and rider categories.
I reviewed the credibility and integrity of the data by checking for missing values, inconsistencies, and potential bias.
Dataset Limitations:

No ability to identify duplicate entries or unique riders: The dataset does not include unique identifiers for individual riders, making it difficult to track user behavior over time.
No tag for Single Ride and Day Pass riders. Instead, I identified casual riders based on their average ride duration and estimations, which may introduce some inaccuracies.


In cases where data errors (e.g., negative ride durations) were found, I had to delete the rows as no method was available to correct or fill in the missing information.


Despite these limitations, the data was comprehensive enough to provide actionable insights into casual and member rider behavior.
***
## 3. Process
**Guiding Questions:**

What tools are being used to clean and transform the data?
How is data integrity being ensured?
I used Python and Excel for the data cleaning and transforming process. This involved checking for errors such as missing values, inconsistent formats (e.g., date-time fields). I also filtered the data to ensure only relevant fields were included for analysis (e.g., ride duration, member type).

Data Cleaning Steps:

Standardized date formats.
I performed checks to ensure that the dataset maintained its integrity by verifying the values and removing invalid records.

`# same day check and time duration

import pandas as pd
import numpy as np

# File path
file_path = ''

# Load the CSV file into a DataFrame
df = pd.read_csv(file_path)

# Display the first few rows to ensure it's loaded correctly
print("Initial DataFrame preview:")
print(df.head())

# Check for missing values in the relevant columns
print("\nMissing values in 'start_day', 'end_day', 'Time', and 'end_Time':")
print(df[['start_day', 'end_day', 'Time', 'end_Time']].isna().sum())

# Define a function to check if 'start_day' and 'end_day' are the same
def check_day_equality(start, end):
    if pd.notna(start) and pd.notna(end):
        return start == end
    return False

# Apply the function and create a new column 'day_check' to indicate if the days are the same
df['day_check'] = df.apply(lambda row: check_day_equality(row['start_day'], row['end_day']), axis=1)

# Convert the columns to datetime.time format for time difference calculation
df['Time'] = pd.to_datetime(df['Time'], format='%H:%M:%S').dt.time
df['end_Time'] = pd.to_datetime(df['end_Time'], format='%H:%M:%S').dt.time

# Function to calculate the time difference in minutes
def calculate_time_difference(start_time, end_time):
    if pd.notna(start_time) and pd.notna(end_time):
        start_dt = pd.Timestamp.combine(pd.Timestamp.today(), start_time)
        end_dt = pd.Timestamp.combine(pd.Timestamp.today(), end_time)
        
        # If end time is before start time, assume end_time is on the next day
        if end_dt < start_dt:
            end_dt += pd.DateOffset(days=1)
        
        # Calculate the difference in minutes
        duration = (end_dt - start_dt).total_seconds() / 60
        return np.round(duration)  # Return the rounded difference in minutes
    
    return np.nan  # Return NaN if either time is not valid

# Apply the function and store the results in a new column 'time_difference'
df['time_difference'] = df.apply(lambda row: calculate_time_difference(row['Time'], row['end_Time']), axis=1)

# Define the output file path
output_file_path = 'C:/Users/gofra/Downloads/Capstone data analytics/codes/202211-divvy-tripdata_with_day_check_and_time_difference.csv'

# Save the updated DataFrame to a new CSV file
df.to_csv(output_file_path, index=False)

print("Day check and time difference calculation completed and saved to columns 'day_check' and 'time_difference'!")`