ATTENDRA: QR Attendance Management System

Final-Term Project for Data Structures and Algorithms (DSA)
Section: K23 - Group 8
Members:
- Bernard Longakit
- Michelle Eufemio

About the Project
ATTENDRA: QR Attendance Management System is a Java console program for tracking student QR attendance, class schedules, tasks, and study materials. It has separate menus for students, teachers, and office staff.

Features
- Teacher QR code generation and student QR attendance check-in
- Attendance record viewing for teachers and office staff
- Class schedule viewing and searching
- Task management and deadline reminders
- PDF study material upload and reviewer generation
- Practice quizzes, score checking, and weak topic tracking

Data Structures and Algorithms Used
- HashMap: Used to look up users by ID during login.
- Queue (LinkedList): Used to record student attendance in FIFO order.
- PriorityQueue: Used to order task reminders by earliest deadline.
- CustomResizableArray: Custom dynamic array built to store text extracted from uploaded PDF files.
- ArrayList and Sorting/Searching: Used to store records, search schedules by subject, and sort tasks by deadline.

Dependencies and System Requirements
- Java Development Kit (JDK) 11 or newer.
- No external libraries or .jar dependencies are required. The program uses only standard Java packages (java.util, java.io, java.nio, and javax.swing).
- No external database setup is needed; sample records load automatically on startup.

How to Run
1. Download dsa.java from this repository.
2. Open your terminal or command prompt in the folder where dsa.java is saved.
3. Compile and run the program using these commands:

javac dsa.java
java dsa

Sample Accounts for Testing
- Student 1: 2026001 (Bernard)
- Student 2: 2026002 (Michelle)
- Teacher: T001
- Office Staff: S001

Default room QR code for attendance: CIT2026
