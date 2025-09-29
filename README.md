# Student Management System (Java)

Project Information
-------------------
- Course: Java Programming Lab
- Faculty: Dr. Manish Kumar
- Assignment: Lab Assignment 2 – Inheritance, Interfaces, and Modular Design
- Student Name: Aditya Shibu
- Roll No: 2401201047
- GitHub: https://github.com/Vic-41148

Problem Statement
-----------------
Design and implement a Student Management System using inheritance, polymorphism, and interfaces. The system consists of:

1. An abstract class Person with common fields such as name and email
2. A concrete class Student that extends Person with additional fields: rollNo, course, marks, grade
3. An interface RecordActions with methods to add, delete, update, search, and view student records
4. A StudentManager class to handle student records and prevent duplicate roll numbers

The system should demonstrate method overriding, method overloading, and the use of abstract methods.

Objectives
----------
- Implement key object-oriented principles such as inheritance, interfaces, and abstract classes
- Apply method overloading and overriding
- Organize Java programs into multiple packages
- Work with polymorphism (static and dynamic)

Class Hierarchy
---------------
- Person (Abstract Class)
  - Fields: name, email
  - Method: displayInfo()

- Student (Inherits Person)
  - Fields: rollNo, course, marks, grade
  - Method: displayInfo() → Overrides Person.displayInfo()

- RecordActions (Interface)
  - Methods: addStudent(), deleteStudent(), updateStudent(), searchStudent(), viewAllStudents()

- StudentManager (Implements RecordActions)
  - Methods: Implements CRUD operations on student records

Data Types
----------
- String: name, email, course
- int: rollNo
- double: marks
- List<Student>: student storage
- Map<Integer, Student>: student management

Expected Output
---------------
Student Info:
Roll No: 101
Name: Ankit
Email: ankit@mail.com
Course: B.Tech

Student Info:
Roll No: 102
Name: Riya
Email: riya@mail.com
Course: M.Tech

[Note] Overloaded display method:
Student Info:
Roll No: 101
Name: Ankit
Email: ankit@mail.com
Course: B.Tech

Guidelines
----------
- Use inheritance to create Student class extending Person
- Implement RecordActions interface in StudentManager
- Organize classes into packages (model, service)

Improvements / Adjustments
--------------------------
- Extend interface to include sorting and updating operations
- Use HashMap for more efficient student management

Submission Guidelines
--------------------
- Submit Java code with all necessary classes and interfaces
- Ensure code is properly organized with packages

Performance Metrics (Out of 10 Marks)
------------------------------------
- Inheritance and Method Overloading → 3
- Interface Implementation → 2
- Abstract Class and Polymorphism → 2
- Code Organization (Packages) → 2
- Code Quality and Documentation → 1

Developed by Aditya Shibu (Roll No: 2401201047)
