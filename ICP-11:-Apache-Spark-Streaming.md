# ICP 11: Apache Spark Streaming
Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. ... Spark Streaming provides a high-level abstraction called discretized stream or DStream, which represents a continuous stream of data.
## Objectives
* Learn basics of Apache Spark Streaming
* What is the need of streaming in Apache Spark,
* Streaming in Spark architecture
* How streaming works in Spark. 
* Understanding what are the Spark streaming sources and various Streaming Operations in Spark

## What is Apache Spark Streaming?
A data stream is an unbounded sequence of data arriving continuously. Streaming divides continuously flowing input data into discrete units for further processing. Stream processing is low latency processing and analyzing of streaming data.

Spark Streaming was added to Apache Spark in 2013, an extension of the core Spark API that provides scalable, high-throughput and fault-tolerant stream processing of live data streams. Data ingestion can be done from many sources like Kafka, Apache Flume, Amazon Kinesis or TCP sockets and processing can be done using complex algorithms that are expressed with high-level functions like map, reduce, join and window. Finally, processed data can be pushed out to filesystems, databases and live dashboards.

Its internal working is as follows. Live input data streams is received and divided into batches by Spark streaming, these batches are then processed by the Spark engine to generate the final stream of results in batches.

Its key abstraction is Apache Spark Discretized Stream or, in short, a Spark DStream, which represents a stream of data divided into small batches. DStreams are built on Spark RDDs, Spark’s core data abstraction. This allows Streaming in Spark to seamlessly integrate with any other Apache Spark components like Spark MLlib and Spark SQL.

## In class exercise:

## 1.	Spark Streaming using Log File Generator
We are using a log generator python script which reads some lines of a file (lorem.txt) and writes to a separate log file in  'log' folder. 

[Please click on the link to reach to the source code](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/SourceCode/spark-streaming/file.py)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question1/1.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question1/3.png)

Then each log file is streamed into Apache Spark code with streaming.py. 

[Please click on the link to reach to the source code](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/SourceCode/spark-streaming/streaming.py)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question1/2.png)

Finally, **Wordcount** algorithm is implemented on each line of every log file. 

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question1/4.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question1/5.png)




## 2.	Spark Streaming for TCP Socket
## a.	Spark Streaming for TCP Socket Using NetCat 
[Please click on the link to reach to the source code](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/SourceCode/spark-streaming/SparkSocket.py)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/nc1.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/nc3.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/nc4.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/nc5.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/nc6.png)

## b.	Spark Streaming for TCP Socket Using File

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/spark-streaming%20%5BD__UMKC___Spring2020_CS5590BDP_Module-2_Lesson4_spark-streaming%5D%20-%20..._SparkSocket.py%20-%20PyCharm%204_16_2020%2012_52_16%20AM.png)

[Please click on the link to reach to the source code](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/SourceCode/SparkStreamingScala/src/main/scala/NetworkWordCount.scala)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/ss1.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/ss2.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/question2/ss3.png)


## 3.	Spark Streaming for Character Frequency using TCP Socket (Bonus)


![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/bonus/1.png)

[Please click on the link to reach the source code](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/SourceCode/SparkStreamingScala/src/main/scala/characacter_frequency/TCPStreamCharacterFrequency.scala)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/bonus/input.png)

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-11/Documentation/bonus/2.png)





References:

https://spark.apache.org/docs/latest/streaming-programming-guide.html

https://data-flair.training/blogs/apache-spark-streaming-tutorial/

https://www.edureka.co/blog/spark-streaming/ 


