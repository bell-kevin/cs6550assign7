<a name="readme-top"></a>

# 


Skip To Content
Dashboard

    Kevin Bell
    Account
    Dashboard
    Courses
    Groups
    Calendar
    Inbox
    History
    Kaltura
    My Media
    Help


      

    CS 6550 ONL Spring 2026 31855AssignmentsModule 7 Assignment: Query Processing

Spring 2026

    Home
    Announcements
    Modules
    Assignments
    Discussions
    Quizzes
    Grades
    Syllabus
    People
    Chat
    Starfish
    Course Evaluations
    Zoom
    Lucid (Whiteboard)
    VitalSource Course Materials
    Simple Syllabus
    Student Resources

Module 7 Assignment: Query Processing
Module 7 Assignment: Query Processing
Due: Mon Mar 9, 2026 11:59pmDue: Mon Mar 9, 2026 11:59pm
Ungraded, 100 Possible Points100 Points Possible
Attempt
In Progress
NEXT UP: Submit Assignment
Unlimited Attempts Allowed
📜 Purpose

Apply query processing principles
🏆 Goals

    Explain the estimated execution plan of the query.
    Determine which join, select algorithms will be used for a given query. 

📋 Requirements

Question 1 (20):

Consider the following query. 

SELECT *
FROM student
inner join takes on student.ID = takes.ID

When I generated the estimated execution plan, it performs merge join. Generate the estimated execution plan for big database and observe that it generates merge join. 

(1) Explain the reason why it uses merge join (2) As we discussed, merge join is preceded by sort step. We don't see any sorting step. Explain the reason. 

Question 2 (20):

Consider the following query. 

SELECT *
FROM student
inner join takes on student.ID = takes.ID
where student.name = 'Fonseca'

Consider the bigger database.

Assume that we only have primary key on student.ID column. What strategy (From A1 to A9) will be used to perform the search on student name?

Generate the estimated execution plan. 

Now create a non-clustered index on student.name column in student table. What strategy will be used to perform the search on student name?

For both situation, generate estimated execution plan? Do you see any difference in the estimated execution plan? If so, explain the difference. 

 

Question 3 (20):

Consider the following tables. 

A(A1, A2, A3, A4)

B(B1, B2, B3)

All columns are varchar(50). The tables don't have any primary keys and foreign keys. 

A has 1 million rows. 

B has 2 million rows.

Consider the following queries.

select *

from A 

inner join B on A. A1 = B.B1 and A.A2 = B.B2

Consider the following joins are possible. Nested loop join, indexed loop join, merge join and hash join. Which join will be used? Explain the reason. 

 

Question 4 (20):

Consider the following tables. 

A(A1, A2, A3, A4)

B(B1, B2, B3)

All columns are int. The tables don't have any primary keys and foreign keys. 

A has 100 rows. 

B has 200 rows.

Consider the following queries.

select *

from A 

inner join B on A. A1 = B.B1

Consider the following joins are possible. Nested loop join, indexed loop join, merge join and hash join. Which join will be used? Explain the reason. 

 

 

Question 5 (20):

Consider the following query. 

select * from section
inner join takes on section.sec_id = takes.sec_id and section.course_id = takes.course_id and section.year = takes.year and section.semester = takes.semester
inner join time_slot on section.time_slot_id = time_slot.time_slot_id

Generate the estimated execution plan for this query for big database. 

What kind of joins does it have(nested loop, merge, hash, etc.)? Explain the reasoning for each join. 

 
📌 Additional Instructions
Submission

Submit your answers in a single file assignment7.docx/pdf/txt. 

Choose a submission type



<p align="right"><a href="#readme-top">back to top</a></p>
