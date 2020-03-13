ICP-07: Cassandra

## Installation:
1. Download Python 2.7.X (https://www.python.org/downloads/release/python-2717/)
2. Install Python and during installation select Entire python paths
3. Download Cassandra Version 3.11.6 or latest (http://cassandra.apache.org/download/)
4. Extract it in you localsystem, i.e., C Drive
5. Add envrionemnt variable CASSNADRA_HOME with value "C:\apache-cassandra-3.11.6"
6. Navigate to "C:\apache-cassandra-3.11.6\bin" folder
7. Open command terminal window as administratior, navigate to "C:\apache-cassandra-3.11.6\bin" and Type "cassandra.bat -f" for starting cassandra server on localhost
8. Wait for server to initialize completely for atleast 3 - 5 minutes
9. open new terminal windows navigate to "C:\apache-cassandra-3.11.6\bin" and type "cqlsh"

**How to run Cassandra:**

 c:\python27\python cqlsh.py (If you have several Python versions installed on your system)

***

**To create new keyspace** 

`create keyspace test with replication={'class':'SimpleStrategy', 'replication_factor':1};`

**To display all keyspaces**

`desc keyspaces;` 

**To use created keyspace**

`use test;`

**To create new table called emp**

`test> create table emp (employee_id int PRIMARY KEY, department text, lastname text, years_with_company int, hiredate text, jobtitle text, salary int, managerid int);`

**To load file into created new tables**

`test> copy emp (employee_id, department, lastname, years_with_company, hiredate, jobtitle, salary, managerid) from 'D:\UMKC\__Spring2020\CS5590BDP\Lesson7\employee_entries.csv' WITH DELIMITER='|' AND HEADER = TRUE;`

**To print the data loaded in employees**

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-07/Documentation/Screenshot%20(16).png)

**To select id, lastname, jobtitle, hire date from the employees table.**

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-07/Documentation/Screenshot%20(17).png)

**To last name, salary from employees table where jobtitle is clerks.**
![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-07/Documentation/Screenshot%20(18).png)

**Select lastname and salary from employees table where jobtitle is "manager".**

![](https://github.com/acikgozmehmet/BigDataProgramming/blob/master/ICP-07/Documentation/Screenshot%20(19).png)



