# University-Management-Database


## A MySQL/MariaDB database for running the basics of a university: departments, instructors, courses, students, enrolments, grades, exams, timetables and attendance.

## Files
universitydb.sql creates the database, the tables, constraints and indexes, and loads sample data.
universitydb_queries.sql contains 12 example queries, from simple lookups to joins and aggregated reports.
universitydb ER Diagram.png shows the tables and how they relate.
Running it

Load the schema and sample data:

bash
mysql -u root -p < universitydb.sql

Then run the queries:

bash
mysql -u root -p < universitydb_queries.sql

## Requirements

MySQL 8.0.16 or later, or MariaDB 10.2 or later (needed for the CHECK constraints on phone numbers and semesters).
