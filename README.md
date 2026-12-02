# SQLBridge-setup
 "Setting up and connecting MySQL Server with MySQL Workbench using a local connection."

 # MySQL Installation and Database Setup

## Description
Installed MySQL Community Server and MySQL Workbench. Configured the MySQL connection and practiced basic SQL commands.

## Tools Used
- MySQL Community Server 8.0.46
- MySQL Workbench
- Command Prompt (CMD)
- SQL

## Steps Performed

1. Installed MySQL Community Server.
2. Installed MySQL Workbench.
3. Checked the MySQL installation using `mysql --version`.
4. Connected to MySQL Server using Command Prompt.
5. Connected to the local MySQL Server using MySQL Workbench.
6. Created a database named `products`.
7. Created a table named `product_details`.
8. Inserted 5 product records into the table.
9. Retrieved the records using the `SELECT` query.

## SQL Commands Practiced

- CREATE DATABASE
- CREATE TABLE
- INSERT INTO
- SELECT *
- TRUNCATE TABLE

queries:
 create database products;
SHOW databases;
use products;

CREATE table product_details(
product_id INT,
product_name varchar(30),
product_price int);
INSERT into product_details
values (1,'shampoo',200),
(2,'soap',100),
(3,'bodylotion',250),
(4,'conditioner',350),
(5,'facewash',150);
SELECT * From product_details; 
truncate table product_details;
INSERT into product_details
values (1,'shampoo',200),
(2,'soap',100),
(3,'bodylotion',250),
(4,'conditioner',350),
(5,'facewash',150);
SELECT * From product_details; 



## Output
Successfully installed MySQL, connected to the local server, created a database and table, and inserted and retrieved 5 product records.


<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/9c0153fa-6949-4fe9-b00f-f3a4006fc2e1" />



## Screenshots
Screenshots of MySQL installation

<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/19570a33-c712-4672-810d-7b813dd8436d" />

<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/f75b2e64-463b-4c9e-8eb1-e8d347510349" />


server connection

<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/99483cc7-4cac-44b1-a857-08354fa31b43" />


Workbench configuration, and SQL query execution are included in this repository.

<img width="1920" height="1080" alt="4" src="https://github.com/user-attachments/assets/af99db7d-0690-480f-a07e-3bf21069cb16" />

<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/1e889013-dcc6-45f1-9b17-32e2acd4ce76" />



## Status
Completed successfully.
<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/02657e1c-2e34-4618-a1b4-94a14fc71157" />
