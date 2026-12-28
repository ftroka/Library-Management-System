# Project Outline

## 1. Introduction

Our project's title for Database Management Systems Course is Library Management System. The main purpose is to design a database that can store and organize information about books, library members, employees and daily library activities.

We decided to use a multi-branch library as the idea for our project. This means that the system will keep track of books and their copies in different library branches, instead of treating the library as a single location.

## 2. What We Want to Build

The database will cover the main activities that take place in a library.

It will store information about:

- Books, authors, publishers and categories.
- Library branches and available book copies.
- Members and library employees.
- Book borrowing and returning.
- Book reservations.
- Overdue fines and payments.

For example, when a member borrows a book, the database should record which member borrowed it, which physical copy was borrowed, when it was borrowed, and when it should be returned.

Keeping information about a book separate from its physical copies will also help us track how many copies are available and where they are located.

## 3. Main Goals

During this project, we want to:

- Identify the main entities and their attributes.
- Define the relationships between the entities.
- Create an Entity-Relationship Diagram (ERD).
- Convert the ERD into a relational schema.
- Apply normalization to avoid unnecessary data duplication.
- Create the database using SQL.
- Add sample records to test the database.
- Write at least 20 SQL queries that could be useful for library management.

## 4. Main Idea for Improving the Database

One of the main things we want to focus on is database organization.

For example, storing author information directly in every book record could lead to repeated data, especially when an author has written several books. We plan to separate this information into different tables and connect them through relationships as learned during our laboratory hours in class.

We also plan to separate books from their physical copies. This will make it possible to track each copy independently, including its branch and availability.

We will use normalization and appropriate constraints to reduce duplicate information and help keep the data correct.

## 5. Project Steps

We plan to complete the project in the following order:

### Step 1 – Requirements

We will decide what information the library needs to store and define the main rules of the system.

### Step 2 – ER Diagram

We will identify the entities, attributes, and relationships and represent them in an ER diagram.

### Step 3 – Relational Schema

We will convert the ER diagram into tables and define primary and foreign keys.

### Step 4 – Normalization

We will check the tables for unnecessary duplication and apply the appropriate normalization rules.

### Step 5 – SQL Implementation

We will write the SQL statements needed to create the tables and insert sample data.

### Step 6 – Queries and Testing

We will prepare at least 20 managerial queries and test whether they return the expected results.

### Step 7 – Final Documentation

We will organize the completed work, review the files, and prepare the final project submission.

## 6. Expected Result

At the end of the project, we expect to have a working relational database for a multi-branch library.

It should be possible to store and manage library information, follow borrowing activities, check book availability, and generate reports using SQL queries.

The project will focus on database design and implementation. We are not planning to develop a separate website or application unless it is required by the course.

The database platform will be selected according to the instructor's requirements.
