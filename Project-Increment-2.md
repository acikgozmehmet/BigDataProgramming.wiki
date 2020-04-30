# Twitter Data Analysis-Visualization & Classification (?)
## Increment-2
**Team 1a: (Mehmet, Jonathan)**
# Introduction

The advances in science and technology have made the modern lifestyle more interactive with people through social media such as twitter. With the advances in technology, people started to be more active in Twitter by sharing their ideas, criticism, support. It has become a new way for people to communicate among themselves in addition to actual use cases in business, marketing, and education etc.

Besides this personal use of Twitter, it also provides valuable information about the global threats such as COVID19 pandemic. We believe that Twitter messages provide instant pictures of threat that will shed light to unseen part of the pandemic. 

# Background
The work presented in this document is an extension of the previous work (Increment-1). The previous work included analysis of data set, implementing Map-Reduce to get some insight of the data and sentiment analysis in Hive.

With the work in Phase 2, some extra analysis are performed in SparkSQL and visualized by cutting edge technologies available. With the in-depth analysis of data set, a classification model is going to be built by finding the correlation between some fields in schema of data set. 
# Model
 The flow of the model starts with creation of Twitter Developer account to stream the Twitter data. The Twitter data is collected with the Twitter4j library by filtering "English" language to have a unique language in the data. This approach saves valuable time in cleaning the data. Then the data is stored in HDFS file system for further analysis. A set of Map-Reduce algorithm is implemented in order to get the preliminary insight of the data which will be used in the modelling part of the flow.

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/flowDiagram.jpg)

# Dataset
o	Detailed description of Dataset

The data set used in this project is collected on between 2.30-6.51 UTC on March 13 and March 14. The data set contains almost 200.000 tweets.  
  
o	Detail design of Features with diagram
#	Analysis of data
As we all know, Hadoop and the MapReduce frameworks have been around for a long time now in big data analytics. But these frameworks require a lot of read-write operations on a hard disk which makes it very expensive in terms of time and speed. 

Apache Spark is the most effective data processing framework in enterprises today. It’s true that the cost of Spark is high as it requires a lot of RAM for in-memory computation but it’s still a hot favorite among Data Scientists and Big Data Engineers.

Spark SQL is an amazing blend of relational processing and Spark’s functional programming. It provides support for various data sources and makes it possible to make SQL queries, resulting in a very powerful tool for analyzing structured data at scale.

Here are some of the Spark SQL features:

* Query Structure Data within Spark Programs
* Compatible with Hive
* One Way to Access Data
* Performance and Scalability
* User-Defined Functions

We used the following queries in SparkSQL in order to better understand the data that will eventually help us in building the model.

### Top 10 Countries where Twitter messages are tweeted.

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/country.png)

### Tweets Distribution in USA 

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/Tweets_Distribution_in_USA.png)

### Top 10 Tweeters 

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/people_tweets_most.png)

### Top 10 People Who Have Most Friends

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/people_with_most_friends.png)

### Hashtags Distribution

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/hashtags_distribution.png)

### Tweet Distribution according to time-Time series

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/tweets_distributionPerMinute.png)

### Top 10 Devices Used in the Tweets

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/devices.png)

### Tweets by Verified & Unverified Users

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-2/Documentation/verified_users.png)

o	Data Pre-processing through integration of lectures (at least 4) from module 1 and 2
o	Graph model with explanation
# Implementation
o	Algorithms / Pseudocode
o	Explanation of implementation
# Results
o	Diagrams for results with detailed explanation
# Project Management
o	Implementation status report 
           Work completed (should be >= 85%): 
•	   Description
•	   Responsibility (Task, Person)
•	   Contributions (members/percentage)
o	Work to be completed (Little modification of results for better accuracy and report)
•	   Description
•	   Responsibility (Task, Person)
•	   Issues/Concerns

# References/Bibliography

https://github.com/JAWolfe04/CS5590-Group-Project/wiki
https://www.analyticsvidhya.com/blog/2020/02/hands-on-tutorial-spark-sql-analyze-data/
