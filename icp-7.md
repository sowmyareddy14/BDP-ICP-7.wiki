# ICP7

## This ICP is about Cassandra and Executing queries in Cassandra using Cassandra query language.

### Opening CQL Shell 

After downloading and installing Cassandra, environmental variable is added and then executed the below commands to start the shell. (commands should be executed from the path where Cassandra bin folder is present)

### Commands 

cassandra.bat -f

cqlsh

## Employee Dataset

### Created Keyspace - test1

cqlsh> create keyspace test1 with replication={'class':'SimpleStrategy', 'replication_factor':1};

### Switch to the created keyspace

cqlsh> USE test1;

### Created table Employees

create table test1.employees (employee_id int, department text, lastname text, years_with_company int, hiredate date, jobtitle text, salary int, managerid int, primary key(employee_id));

### Copying data into table

copy employees (employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 'E:\UMKC\Summer Sem\BDP\ICP7\employee_entries.csv' with delimiter='|' and HEADER=true;

![](https://github.com/sowmyareddy14/BDP-ICP-7/blob/master/table.PNG)

## Queries

(1) select employee_id, lastname, jobtitle, hiredate from employees;


![](https://github.com/sowmyareddy14/BDP-ICP-7/blob/master/Documentation/query-1.png)


(2) select lastname, salary from employees where jobtitle='clerk' allow filtering;


![](https://github.com/sowmyareddy14/BDP-ICP-7/blob/master/Documentation/query-2.png)


(3) select lastname, jobtitle, salary from employees where hiredate = '2000-02-18' allow filtering;


![](https://github.com/sowmyareddy14/BDP-ICP-7/blob/master/Documentation/query-3.png)


(4) CREATE FUNCTION IF NOT EXISTS calculateAnnual (input int) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return Integer.valueOf(input.intValue() * 12)';

select lastname, calculateAnnual(salary) as AnnualSalary from employees;


![](https://github.com/sowmyareddy14/BDP-ICP-7/blob/master/Documentation/query-4.png)


(5) select lastname, salary, managerid from employees where salary = 45000 allow filtering;


![](https://github.com/sowmyareddy14/BDP-ICP-7/blob/master/Documentation/query-5.png)


## Bonus 

(1)  create function if not exists convertName (name text) called on null input returns text language java as 'return name.substring(0, 1).toUpperCase() + name.substring(1);';

CREATE CUSTOM INDEX lastname_prefix_idx ON employees (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = {'mode': 'PREFIX', 'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.StandardAnalyzer', 'case_sensitive': 'false'};

select convertName(lastname) from employees;


![](https://github.com/sowmyareddy14/BDP-ICP-7/blob/master/Documentation/bonus-1.png)


(2)  Creating books table and copying data into the table

create table icp7.books (book_id int, category text, title text, author text, publisher text, pub_date date, number_pages int, primary key(book_id));

copy books (book_id, category, title, author, publisher, pub_date, number_pages) from 'E:\UMKC\Summer Sem\BDP\ICP7\book_entries.csv' with delimiter='|' and HEADER=true;

Executed Queries as follow 

select * from books;

select * from books where pub_date > '2013-08-10' and pub_date < '2014-09-30' allow filtering;

select * from books where number_pages > 500 allow filtering;


![](https://github.com/sowmyareddy14/BDP-ICP-7/blob/master/Documentation/bonus-2.png)










