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
o	Detail design of Features with diagram
#	Analysis of data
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

