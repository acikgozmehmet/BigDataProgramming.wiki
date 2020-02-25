# ICP 05: Sqoop is a transfer tool between Hadoop and SQL or Relational Databases
## Objectives
1. Installation: Verifying Sqoop and MySQL installation
2. Use Sqoop to import and export mySQL Tables to HDFS.
3. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases
4. Perform three queries from databases

***
## 1. Installation: Verifying Sqoop and MySQL installation
`sudo service mysqld start`

`mysql -uroot -pcloudera`



## 2. Use Sqoop to import and export mySQL Tables to HDFS.

### Step 1: List databases already in MySQL:
### Step 2: Create a new database named student:
### Step 3: Set the created database as your current database:
### Step 4: Create a new table called student:
### Step 5: Insert some data into the student table:
### Step 6: Print the table and make sure the values are inserted:
### Step 7: We have our table in MySQL and now, we need to push it to the hdfs using sqoop :
### Step 8: Check in the pushed folder in hdfs:
### Step 9: Print the content inside the pushed file:
### Step 10: Create a new table called student_exported_from_hadoop:
### Step 11: Export data from HDFS into MySQL:
### Step 12: Verify whether the hdfs data is successfully exported to newly created table in MySQL:

## 3. Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases



## 4. Perform three queries from databases

## References:
