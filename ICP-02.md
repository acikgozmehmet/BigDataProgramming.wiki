# Hadoop MapReduce and Hadoop Distributed File System (HDFS)


![MapReduce_Process](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/MapReduce_Process.jpg)


### 1.	Counting the frequency of words in the given input with MapReduce algorithm

[https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/SourceCode/WordCount.zip](WordCount)

`hadoop fs -mkdir /user/cloudera/icp2`

`hadoop fs -mkdir /user/cloudera/icp2/input_wordcount`

`hadoop fs -put sample.txt /user/cloudera/icp2/input_wordcount`



![Sample.txt](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_03_02_2020_20_01_10.png)


`hadoop jar WordCount-1.0-SNAPSHOT.jar WordCount /user/cloudera/icp2/input_wordcount /user/cloudera/icp2/output_wordcount`

`hadoop fs -ls /user/cloudera/icp2/output_wordcount`

`hadoop fs -cat /user/cloudera/icp2/output_wordcount/part-r-00000`


![Output-Sample.txt](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_03_02_2020_20_02_10.png)


### 2.	Counting the frequency of  words in given text file that starts with letter ‘a’


![Code#2](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/Reducer_Code_For_Words_Starting_With_a.PNG)

`hadoop fs -mkdir /user/cloudera/icp2/input_wordstartingwitha `

`hadoop fs -put inputfile /user/cloudera/icp2/input_wordcount`


![Words starting with 'a'](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_03_02_2020_20_02_49.png)


`hadoop jar WordCountStartingWithA-1.0-SNAPSHOT.jar WordCount /user/cloudera/icp2/input_wordstartingwitha /user/cloudera/icp2/output_wordstartingwitha`

`hadoop fs -ls /user/cloudera/icp2/output_wordstartingwitha`

`hadoop fs -cat /user/cloudera/icp2/output_wordstartingwitha/part-r-00000`


![output-starting with 'a'](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_03_02_2020_20_03_22.png)

### **Bonus Question**: Determine the prime number in input and print number only once

![Code#Bonus](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/Reducer_Code_For_Primenumbers.PNG)

`hadoop fs -mkdir /user/cloudera/icp2/input_numbers`

`hadoop fs -put numbers /user/cloudera/icp2/input_numbers`




![numbers](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_03_02_2020_20_03_47.png)

`hadoop jar PrimeNumber-1.0-SNAPSHOT.jar WordCount /user/cloudera/icp2/input_numbers /user/cloudera/icp2/output_numbers`

`hadoop fs -cat /user/cloudera/icp2/output_numbers/part-r-00000`

![output-numbers](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-02/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_03_02_2020_20_04_17.png)
