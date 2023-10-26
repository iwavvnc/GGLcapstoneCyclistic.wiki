Course: [Google Data Analytics Capstone: Complete a Case Study](https://www.coursera.org/learn/google-data-analytics-capstone)
# Introduction
In this case study, I will perform many real-world tasks of a junior data
analyst. I will work for a fictional company, Cyclistic, and meet different characters and team members. In order to answer the
key business questions, I will follow the steps of the data analysis process: ask, prepare, process, analyze, share, and act.
## Links:
Data source: [Divvy tripdata](https://divvy-tripdata.s3.amazonaws.com/index.html)

R scripts: 
1. Data combining
2. Data exploration
3. Data cleaning
4. Data analysis
5. Data visualization

# Scenario
A bike-share program that features more than 5,800 bicycles and 600 docking stations. Cyclistic sets itself apart by also offering reclining bikes, hand tricycles, and cargo bikes, making bike-share more inclusive to people with disabilities and riders who can’t use a standard two-wheeled bike. The majority of riders opt for traditional bikes; about 8% of riders use the assistive options. Cyclistic users are more likely to ride for leisure, but about 30% use them to commute to work each day.

Until now, Cyclistic’s marketing strategy relied on building general awareness and appealing to broad consumer segments. One approach that helped make these things possible was the flexibility of its pricing plans: single-ride passes, full-day passes, and annual memberships. Customers who purchase single-ride or full-day passes are referred to as casual riders. Customers who purchase annual memberships are Cyclistic members.

Cyclistic’s finance analysts have concluded that annual members are much more profitable than casual riders. Although the pricing flexibility helps Cyclistic attract more customers, Moreno (the director of marketing and my manager) believes that maximizing the number of annual members will be key to future growth. Rather than creating a marketing campaign that targets all-new customers, Moreno believes there is a very good chance to convert casual riders into members. She notes that casual riders are already aware of the Cyclistic program and have chosen Cyclistic for their mobility needs.

Moreno has set a clear goal: Design marketing strategies aimed at converting casual riders into annual members. In order to do that, however, the marketing analyst team needs to better understand how annual members and casual riders differ, why casual riders would buy a membership, and how digital media could affect their marketing tactics. Moreno and her team are interested in analyzing the Cyclistic historical bike trip data to identify trends.
## Task
I am assuming to be a junior data analyst working in the marketing analyst team at Cyclistic, a bike-share company in Chicago. The director of marketing believes the company’s future success depends on maximizing the number of annual memberships. Therefore, my team wants to understand how casual riders and annual members use Cyclistic bikes differently. From these insights, my team will design a new marketing strategy to convert casual riders into annual members. But first, Cyclistic executives must approve our recommendations, so they must be backed up with compelling data insights and professional data visualizations.
# 1st step: Ask
In this research I need to identify what is the difference in casual and annual riders behavior. We suppose that these two groups use bikes differently. This information will help to find correlations, casualties and patterns of casual and annual customers and might help to design a roadmap to convert casuals into annuals. 
### Business task:
Find marketing path to convert casual customers into annual customers
### Analysis questions:
1. How do annual members and casual riders use Cyclistic bikes differently?
2. Why would casual riders buy Cyclistic annual memberships?
3. How can Cyclistic use digital media to influence casual riders to become members?

# 2nd step: Prepare
## Data source
I will use data of the Cyclistic trip data for July, August and September of 2023. Source of this data is [here](https://divvy-tripdata.s3.amazonaws.com/index.html). This is artificial public data provided by Motivate International Inc. under this [license](https://divvybikes.com/data-license-agreement).
## Data organization
I used 12 files containing 13 columns: "ride_id", "rideable_type",   "started_at","ended_at", "start_station_name","start_station_id", "end_station_name",  "end_station_id",  "start_lat", "start_lng",  "end_lat", "end_lng","member_casual" and 2205714 rows. I stored them in 3 variables: data_july, data_august and data_september.
