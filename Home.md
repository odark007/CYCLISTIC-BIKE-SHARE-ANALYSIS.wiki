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


* [Process](https://github.com/odark007/CYCLISTIC-BIKE-SHARE-ANALYSIS/wiki/Home/_edit#3-process) 🛠 


* [Analyze](https://github.com/odark007/CYCLISTIC-BIKE-SHARE-ANALYSIS/wiki/Home/_edit#4-analyze) 📊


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
***

## 4. Analyze
****Guiding Questions:****

What trends or relationships were discovered?


How do these insights help answer the business question?


I conducted a descriptive analysis, focusing on key differences between annual members and casual riders. The analysis revealed several patterns:

The main problem: The distribution. The data confirmed that there are more members than casual users

![Slide6](https://github.com/user-attachments/assets/78326e09-b0b2-4676-b146-4b9e78966779)


Ride type: Next going into the ride type by splitting them up shows give us the visuals below. This helps with clearly seeing the Casual users more clearly.


![Slide7](https://github.com/user-attachments/assets/9829acce-4d6b-47b7-8247-0a4f28c3c4dc)


Ride Duration: Casual riders had significantly longer ride durations, especially on weekends, compared to members who had shorter, more consistent rides.
Peak Usage: Casual riders predominantly used the service during weekends and holidays, while annual members had a more uniform usage throughout the week, including during commuting hours.
Bike Type Usage: Annual members tended to use classic bikes more frequently, while casual riders showed a higher preference for electric bikes.
These insights highlighted the behavioral differences between casual and member riders and showed that casual riders were more inclined to use Cyclistic bikes for leisure activities.