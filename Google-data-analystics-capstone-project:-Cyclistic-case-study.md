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
I used 12 files containing 13 columns: "ride_id", "rideable_type",   "started_at","ended_at", "start_station_name","start_station_id", "end_station_name",  "end_station_id",  "start_lat", "start_lng",  "end_lat", "end_lng","member_casual" and 5674399 rows. 
# 3rd step: Process
## Combining the data
R script: [Data combining](https://github.com/iwavvnc/GGLcapstoneCyclistic/blob/main/1.%20Data%20combining)

I combined 12 csv files into 1 variable called "yeardata" containing data for the past year. 
## Data exploration
R script: [Data exploration](https://github.com/iwavvnc/GGLcapstoneCyclistic/blob/main/2.%20Data%20exploration)

I explored "yeardata" dataframe to check which variables it consist of.
Observations:
1. The function str() shows column names and type of data that are present in the table.
> _'data.frame':	5674399 obs. of  13 variables:_

> _$ ride_id           : chr  "A50255C1E17942AB" "DB692A70BD2DD4E3" "3C02727AAF60F873" "47E653FDC2D99236" ..._

>  _$ rideable_type     : chr  "classic_bike" "electric_bike" "electric_bike" "electric_bike" ..._

> _$ started_at        : chr  "2022-10-14 17:13:30" "2022-10-01 16:29:26" "2022-10-19 18:55:40" "2022-10-31 07:52:36" ..._

>  _$ ended_at          : chr  "2022-10-14 17:19:39" "2022-10-01 16:49:06" "2022-10-19 19:03:30" "2022-10-31 07:58:49" ..._

>  _$ start_station_name: chr  "Noble St & Milwaukee Ave" "Damen Ave & Charleston St" "Hoyne Ave & Balmoral Ave" "Rush St & Cedar St" ..._

>  _$ start_station_id  : chr  "13290" "13288" "655" "KA1504000133" ..._

>  _$ end_station_name  : chr  "Larrabee St & Division St" "Damen Ave & Cullerton St" "Western Ave & Leland Ave" "Orleans St & Chestnut St (NEXT Apts)" ..._

> _$ end_station_id    : chr  "KA1504000079" "13089" "TA1307000140" "620" ..._

>  _$ start_lat         : num  41.9 41.9 42 41.9 41.9 ..._

>  _$ start_lng         : num  -87.7 -87.7 -87.7 -87.6 -87.6 ..._

> _$ end_lat           : num  41.9 41.9 42 41.9 41.9 ..._

>  _$ end_lng           : num  -87.6 -87.7 -87.7 -87.6 -87.6 ..._

> _$ member_casual     : chr  "member" "casual" "member" "member" ..._

2.Then I checked which rows contains null values using. First, I counted how many missing values are present in dataframe in total using sum(is.na()).

 > _[1] 13284_

I explored how many missing values are present in each column using colSums(is.na())

>  ride_id    0  rideable_type    0     started_at 0

> ended_at 0 start_station_name 0  start_station_id 0

> end_station_name  0   end_station_id      0    start_lat 0

> start_lng      0      end_lat     6642       end_lng 6642

> member_casual 0

As you can notice only 2 columns contain missing values "end_lat" and "end_lng".

3. As far as column "ride_id" contain unique values for each ride I checked it for duplicates using sum(duplicated()).

> [1] 0

Dataframe has no duplicates.

4. Column "rideable_type" contain 3 possible values: "electric_bike", "classic_bike" and "docked_bike". I used function table() to visualize it.

> classic_bike 2578418  

> docked_bike 98712 

> electric_bike 2997269 
                      
5. Columns "started_at" and "ended_at" are stored as character type. I have to transform it into date/time type. For that purpose I used mutate() and as_datetime() functions. Variable changed type to POSIXct.

> class(yeardata$started_at)

> [1] "POSIXct" "POSIXt" 

> class(yeardata$ended_at)

> [1] "POSIXct" "POSIXt" 

6. I decided to create a new column showing duration of ride using function difftime(). New column has created and named "duration" and shows difference of "ended_at" and "started_at" in minutes.  I also changed class of this column from POSIXct to numeric to make it capable to be operated.

7. Column "member_casual" contain 2 possible values: member and casual riders. Lets use table() function again.

> casual 2086699 

> member 3587700

8. Columns "start_station_id" and "end_station_id" are basically useless for the further analysis. So I removed them to make R studio operate faster.

## Data Cleaning

R script: [Data cleaning](https://github.com/iwavvnc/GGLcapstoneCyclistic/blob/main/3.%20Data%20cleaning)

Before analyzing the data it is necessary to clean the data. I executed it in couple steps:

1. First of all, I deleted observations containing missing values using function drop_na().

2. I suppose that observations where trip duration is less than a minute has no value for the research. So I deleted them as well using filter() function.

3. Same process I executed for observations with trip duration over 1 day (1440 minutes).

4. I also added 1 more variable "month" to compare observations by months.

5. Before analyzing dataframe contain 5514809 observations in 13 columns.

# 4th step: Analyze & Share

R Script:

