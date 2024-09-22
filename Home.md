# Welcome to the CYCLISTIC-BIKE-SHARE-ANALYSIS wiki!

Author: Godwin France 


Junior Data Analyst


Date: 18th September 2024

Watch [YouTube presentation](https://youtu.be/G7XFwCgs8BQ)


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


* [Share](https://github.com/odark007/CYCLISTIC-BIKE-SHARE-ANALYSIS/wiki/Home/_edit#5-share) 📋


* [Act](https://github.com/odark007/CYCLISTIC-BIKE-SHARE-ANALYSIS/wiki/Home/_edit#6-act) 🧗‍♀️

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

`Acquiring a new customer can cost five times more than retaining an existing customer.
Increasing customer retention by 5% can increase profits from 25-95%.
The success rate of selling to a customer you already have is 60-70%, while the success rate of selling to a new customer is 5-20% — Harvard Business Review`


Average ride duration: Following this metric, Single rid users share similar duration as annual members, while Day Pass users paint a different picture.

![Slide10](https://github.com/user-attachments/assets/7775c1a2-f872-46e5-a9e8-0b26b43b2c39)


Seasonal pattern: The winter season sees a sharp drop in users activities compared to the reaming three seasons with summers seeing peak activities.

![Slide11](https://github.com/user-attachments/assets/dde24ef5-51e3-4fca-8cf1-03f6c483dcf3)


Day of the week: this visualization attempts to see how our clients use the services on a weekly basis. Causal riders tend to prefer the weekends, while annual members have a steady riding behaviour.

![Slide13](https://github.com/user-attachments/assets/721f6317-3dc9-4899-a60c-0dbee93dfbb0)

***
## 5. Share
**Guiding Questions:**

How do the findings relate to the original question?


What is the best way to communicate the findings?


To present the findings effectively, I used R Studio for data visualizations, illustrating the differences in ride duration, usage patterns between casual riders and annual members. The visualizations included:

* A comparison of ride durations between casual and annual riders.
* An analysis of seasonal behavior.
* A comparison in weekly usage.


These visuals, along with a clear narrative, were shared with Lily Moreno and the Cyclistic executive team to help them understand how casual riders behave differently from members. This informed the next steps in marketing strategy development.

***
## 6. Act

**Guiding Questions:**

What are the final recommendations based on the analysis?


How can Cyclistic apply these insights?


Based on the analysis, I made the following key recommendations:

1. Target Leisure Riders with Special Membership Offers: Since casual riders use bikes mainly on weekends and holidays, marketing campaigns should focus on promoting the value of memberships for leisure purposes (e.g., free weekend rides for annual members).

2. Create Promotional Campaigns Targeting Leisure Riders: Casual riders tend to use bikes primarily on weekends and during events. Promotional campaigns should highlight the advantages of annual memberships, particularly for leisure users, by emphasizing the ease of access to bikes during high-demand times. Offering annual members prioritized access during weekends or major city events could also increase the perceived value of membership.

3. Introduce a New Membership Tier for Longer Rides: Casual riders typically take longer rides compared to annual members. Cyclistic could create a specialized membership tier that allows for longer ride durations, catering to those who use bikes for leisure and exploration. This option would appeal to casual riders who enjoy extended trips but may find current ride limits restrictive.

4. Introduce Monthly or Seasonal Membership Options: Some casual riders may be hesitant to commit to a full-year membership. Cyclistic should introduce flexible membership plans, such as monthly or seasonal options, allowing casual riders to experience the benefits of membership without a long-term commitment. This approach would act as a trial period, giving riders a taste of the perks of being a member before committing to a year-long plan.

5. Allow Members to Reserve Bikes in Advance: To enhance the value proposition of an annual membership, Cyclistic could implement a feature that allows members to reserve bikes at key stations during peak times (e.g., rush hours, events). This ensures that members always have access to bikes when they need them most, providing an additional layer of convenience and exclusivity that casual riders do not have.

6. Geotargeting and Time-Based Ads for Casual Riders: Cyclistic should implement targeted advertising campaigns aimed at casual riders, using geolocation and time-based ads. For example, running ads during weekends or in areas of the city with high casual rider activity could showcase the benefits of annual membership, such as unlimited rides and potential cost savings. Highlighting these benefits during peak casual riding times would help attract riders who may be ready to transition to an annual plan.



See PowerPoint presentation on [Google Slides](https://docs.google.com/presentation/d/1y4w3fK23XEtqmqurm-mY2wQ4SLk34rlKuO8nISrVBFw/edit?usp=sharing)


Watch [YouTube presentation](https://youtu.be/G7XFwCgs8BQ)
