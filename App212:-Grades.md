## ### ## **App21-02: Grades**

The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course. To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App you can assume that there will only ever be four modules in a course, and no final grade can calculated unless the student has completed four modules (passed with a mark of 40% or more).

You can use an ArrayList to store 4 modules, or you can simply have four attributes in a Course, one for each of the modules.

**Basic Requirements**

The application must have the following features

1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and credit.
5. Module details can be printed.
6. A course must consist of four modules.
7. Four modules can be added to a course.
8. The student's course and four modules can be printed

**Main Requirements**

1. A percentage mark (0-100) can be awarded to a student for each module
2. The course and its four modules and the marks can be printed.
3. A grade can be calculated and printed for each mark
4. An average grade can be calculated for a student having completed 4 modules in a course.
5. Print a student transcript of the course grade and the marks/grades for the four modules.

Marks are always whole numbers and they can be converted into grades using the following conversion table:-

* Mark 0 = NS (Not submitted)
* Marks 1 - 39 = F
* Marks 40 - 49 = D
* Marks 50 - 59 = C
* Marks 60 - 69 = B
* Marks 70 - 100 = A

**Advanced Requirements**

Add a list of students to the course class.
Print out an enrolment list for a course.

**Design**
To be replaced by the student

**Class Diagram**

**Testing Stage 1**
The following tests should be carried out first without any coding:-

* Create and print a student with your name
* Create a course with your course details
* Enrol the student on the course
* Print the student's course
* Create a module (co452 Programming Concepts)
* Add the module to the course.
* Create a ModuleMark
* Set a value for the ModuleMark
* Add a ModuleMark to a student
* Print out the Transcript.

Testing Stage 2
You will see that the Student class cannot print out grades, module details or marks.

Code needs to be added to:-

1. Add four modules to a course.
2. Print out the course with four modules
3. Award test marks for all four modules in the Student class
4. Print out the Student Transcript with four module marks
5. Convert a mark into a grade (in the course class)
6. Print out the Student Transcript with four grades.
7. Calculate an average mark and grade for the Student's course.
8. Print out the average mark and grade in the Student transcript.

**Data Validation Testing**
1. Test that a mark of less than 40 results in a Fail grade and no overall course grade.
2. Test what happens if a mark is set over 100 and less than zero.
3. Test what happens if a 5th module is added.

The tests can be completed using the BlueJ object-bench and some test code. The results recorded in the terminal window and saved as a text file. The text file should be stored in the repository, and a link to that file added here.

To be added by the student

[Link to the Terminal Window Tests Stage 1](https://github.com/BNU-CO452/BlueJ-Apps/wiki/App212-Grades)
[Link to the Terminal Window Tests Stage 2](https://github.com/BNU-CO452/BlueJ-Apps/wiki/App212-Grades)

**Evaluation**

To be Added by the student

Feature/Improvement/Limitation
Feature/Improvement/Limitation
Feature/Improvement/Limitation
Feature/Improvement/Limitation
Feature/Improvement/Limitation