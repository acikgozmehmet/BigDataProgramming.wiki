# ICP 05: Sqoop is a transfer tool between Hadoop and SQL or Relational Databases
## Objectives
1. Installation: Verifying Sqoop and MySQL installation
2. Use Sqoop to import and export mySQL Tables to HDFS.
3. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases
4. Perform three queries from databases

***
## 1. Installation: Verifying Sqoop and MySQL installation
`sudo service mysqld start`

![https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_12_17.png](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_12_17.png)

`mysql -uroot -pcloudera`

![https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_13_28.png](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_13_28.png)


## 2. Use Sqoop to import and export mySQL Tables to HDFS.

### Step 1: List databases already in MySQL:
`show databases;`

![https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_14_20.png](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_14_20.png)

### Step 2: Create a new database named db1:

`create database db1;`

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_14_58.png)

### Step 3: Set the created database as your current database:

`use db1;`
![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_15_24.png)

### Step 4: Create a new table called student:

`create table student (id INT NOT NULL, name VARCHAR(20), major VARCHAR(20), gpa FLOAT, tutorId INT, PRIMARY KEY(id));`

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_18_30.png)

### Step 5: Insert some data into the student table:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_23_10.png)

### Step 6: Print the table and make sure the values are inserted:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_23_31.png)

### Step 7: We have our table in MySQL and now, we need to push it to the hdfs using sqoop :

`sqoop import --connect jdbc:mysql://localhost/db1--username root --password cloudera --table student --m 1` 

 > Please check out step 9 for output

### Step 8: Check in the pushed folder in hdfs:
`hadoop fs -ls`
`hadoop fs -ls student/`

> Please check out step 9 for output

### Step 9: Print the content inside the pushed file:

`hadoop fs -cat student/*`

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_34_54.png)

### Step 10: Create a new table called student_exported_from_hadoop:

`mysql> use db1;`
`mysql > create table student_exported_from_hadoop (id INT NOT NULL, name VARCHAR(20),  major VARCHAR(20), gpa FLOAT, tutorId INT, PRIMARY KEY(id));`

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_39_27.png)

### Step 11: Export data from HDFS into MySQL:

`sqoop export --connect jdbc:mysql://localhost/db1--username root --password cloudera --table student_exported_from_hadoop --export-dir student/part-m-00000`

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_43_25.png)

### Step 12: Verify whether the hdfs data is successfully exported to newly created table in MySQL:

`use db1;`
`show tables;`
`select * from student_exported_from_hadoop;`

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_18_44_32.png)

## 3. Create Hive Tables, Use Sqoop to import and export tables to Relational Databases

### Step 1: hive:

`hive`

> Please check out Step 4 for output

### Step 2: Create a new table called stocks:

> Please check out Step 4 for output

### Step 3: Verify whether table has been created:

> Please check out Step 4 for output

### Step 4: Load data from hdfs to the created hive table:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_19_31_34.png)

### Step 5: Verify whether the data has been imported:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_19_32_18.png)

### Step 6: Verify the table inside hive warehouse:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_19_35_02.png)

### Step 7: Create a table in MySQL:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_19_36_47.png)

### Step 8: Export hive table into created MySQL table using sqoop:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_19_45_37.png)

### Step 9: Verify the exported data from HDFS in MySQL:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_19_46_04.png)

## 4. Perform three queries from databases
### Query-1: Statistics Queries:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_19_59_02.png)

### Query-2: WordCount Queries:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_20_02_48.png)

### Query-3: Identifying Pattern Queries:

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-05/Documentation/VirtualBox_cloudera-quickstart-vm-5.13.0-0-virtualbox_24_02_2020_20_17_54.png)

## References:
