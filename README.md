# SDA_Lab06_Cohesion_Refactoring
## Lab Title
Refactoring a God Class into High-Cohesion Model

##Student Information
Name : Maryam Jamil
Roll No: 2025-Se-06
Program : Bsc Software Engneering
Semester : 3rd Semester
Subject : Software Design and Architecture

## Task 01
### 1.1 Existing Cohesion Type
The original HostelSuperSystem class has coincidental cohesion because it contains unrelated operations such as room allocation, mess management, billings and WiFi maintainance.

### 1.2 Problems
The class contains many unrelated responsibilities.
Changes in one operation may affect other operations.
The class is difficult to maintain and test.
Dividing it into smaller focused classes improve the design.

### 1.3 Refactored Classes
Class | Responsibilities | Cohesion
RoomAllocation | Student room allocation and gym membership | Informational
MessManagement | Breakfast and vegetable stock management | Informational
FinanceAndBilling | Electricity bills , salary and fee receipts | Informational
FacilityMaintainance | WiFi router repair | Functional

## Task 02
### Before Refactoring
![Before Refactoring] (Task02_UML_Class_Diagram/Before Refactoring.png)
### After Refactoring
![After Refactoring] (Task02_UML_Class_Diagram/After Refactoring.png)


## Task 03 : Sequential Cohesion
### Activity Diagram
![Sequential Cohesion] (Task 03_Sequential_cohesion.draw.iio.png)

## Reflection
Through this lab, I have learned different types of cohesion. I learned how to identify coincidental cohesion in a God Class. I also Learned how refactoring divided a large class into smaller, more focused modules.
