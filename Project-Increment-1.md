# Twitter Analysis on Trending Tweeters

## Dataset

Twitter makes public Tweets and replies available to developers, and allow developers to post Tweets via our API. Developers can access Tweets by searching for specific keywords, or requesting a sample of Tweets from specific accounts. These endpoints can easily be used by people to identify, understand and counter misinformation around public health initiatives.

We collected tweets on the topic “coronavirus” and saved them to files to perform further analysis with Hive and Map-Reduce Framework. 

The data we have collected is huge, so processing it in traditional manner is not possible. Hence we decided to use perform our analysis Hadoop Distributed File System to help us solve this problem.

## Detail Design of Features

### MapReduce Framework:

We employed a java-based Map Reduce framework to perform the analysis required for finding the trends in Tweeters. As we all know, a tweet object has the user object which contains information about the owner of the tweet. We decided to create a design which will help us find out the number of tweets by user within a time interval.

**Algorithm**

So, in order to find the top trends in tweeters in a given snapshot, we would need to:
1. Process all tweets and parse out tokens with "user.id_str"
2. Count all the 'user.id_str's.
3. Find out top n 'user.id_str's by sorting them.


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_09_53.png)

[Please click on the link to reach to the source code.](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/SourceCode/MapReduce/TrendsTweeter.java)
## Implementation

In order to perform this analysis we created 2 MapReduce jobs; first one covers from step1 to step3, and the job covers step 4 and step 5

**Step 1: Mapper**

Mapper while tokenizing would collect only the tokens which start by “user.id”.

**Step 2: Combiner**

Combiner would combine all the same user.ids together. 

**Step3: Reducer**

1. At this step, reducer reduces same user.ids and sum-up the total to get the aggregate results.

2. Reducer will determine the total number of tweets by each user.id. It will create an output which is sorted by key values (in this case, it is the user.ids) as  in the mapping phase the shuffle and sort step sorts them alphabetically on the basis of keys.

3. To get the desired out of sorting it on the basis of number of occurrences of each user.id, we would need them to be sorted on the basis of values.

4. So we decided to pass this output to second Map-Reduce job which will swap the key and the value and then perform sort.

**Step 4: Mapper 2**

In the second mapper phase, we tokenize the input and put 2nd token (the number) as key and 1st token (user.id) as value.
While mapping it will shuffle and sort on the basis of key.



**Step 5: Reducer 2**

However, the sorting of the keys by default is in ascending order and we needed to use a Comparator in mapper  In order to get the desired list. In reducer we will swap back the desired result again, namely user.id and occurrences.


## Preliminary Results and Test

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_20_26.png)


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_05_51.png)


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_13_17.png)


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/Project-Increment-1/Documentation/MapReduce/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_13_04_2020_16_16_56.png)


**Rerefences**

https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/user-object

https://github.com/stleary/JSON-java

https://stackoverflow.com/questions/26659753/processing-json-using-java-mapreduce

