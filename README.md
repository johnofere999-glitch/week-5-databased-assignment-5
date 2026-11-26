Week 5 Database Assignment: Database Indexing and Optimization

Overview

This repository contains my Week 5 SQL assignment covering database index management, user account creation, privilege assignment, and password management in MySQL.

Repository Structure

week-5-database-assignment/
├── answers.sql
└── README.md


Questions & SQL Covered

Question 1: Drop an Index

Drops the index named IdxPhone from the customers table (DROP INDEX IdxPhone ON customers;).

Question 2: Create a Database User

Creates a user named bob restricted to localhost with the initial password 'S$cu3r3!'.

Question 3: Grant Database Privileges

Grants the INSERT privilege on all tables within the salesDB database (salesDB.*) to 'bob'@'localhost'.

Question 4: Update User Password

Updates the password for 'bob'@'localhost' to 'P$55!23' using ALTER USER.

How to Run answers.sql

Prerequisites

MySQL Server installed and running with administrative privileges (e.g., root) to manage users and permissions.

The salesDB database available with an IdxPhone index on the customers table prior to running Question 1.

Using the Terminal

mysql -u root -p < answers.sql


Using MySQL Workbench

Open MySQL Workbench and connect using an administrative account (root).

Select salesDB (USE salesDB;), then open and execute answers.sql.
