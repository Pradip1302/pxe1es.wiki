## Project Overview

Build a **web application called "Student Study Planner & Progress Tracker"** that helps students set learning/academic goals, get an auto-generated roadmap broken into milestones, receive weekly to-do lists, and track their progress visually. The system should be simple, clean, and usable by a non-technical student with minimal learning curve.



Software Requirement Specification (SRS)
Project Title: Student Study Planner & Progress Tracker
1. Introduction
1.1 Purpose
The purpose of this project is to develop a web application that helps students manage their academic goals, prepare study plans, organize weekly tasks and track their learning progress. This SRS document describes the requirements and features of the system for developers, testers and users.
1.2 Scope
The application provides a simple platform for students to organize their studies and manage their time effectively.

Objectives:
- Set short-term and long-term academic goals.
- Generate automatic study roadmaps with milestones.
- Create weekly to-do lists.
- Track completed and pending tasks.
- Display progress through charts and percentages.
Included Features: Student registration, login, goal management, roadmap generation, milestone tracking, weekly task management and progress tracking.

Excluded Features: Online classes, video lectures, online examinations, attendance management and direct teacher communication.
1.3 Definitions, Acronyms and Abbreviations
- SRS – Software Requirement Specification.
- UI – User Interface.
- DB – Database.
- AI – Artificial Intelligence.
- API – Application Programming Interface.
- OTP – One Time Password.
- Milestone – A small target used to achieve a bigger goal.
- Dashboard – Main screen displaying student activities and progress.
1.4 References
- IEEE 29148 Software Requirements Standard.
- Software Engineering textbooks.
- Project planning documents.
1.5 Overview
This document describes the system features, overall requirements, interfaces, database, system models, quality attributes, risks and acceptance criteria.
2. Overall Description
2.1 Product Perspective
The Student Study Planner & Progress Tracker is a web-based application that allows students to manage their academic activities from a single platform. It stores goals, milestones, weekly tasks and progress information in a database.
2.2 Product Functions
The main functions of the system are:
- Student registration and login.
- Creating and managing academic goals.
- Automatically generating study roadmaps.
- Dividing goals into smaller milestones.
- Generating weekly to-do lists.
- Updating task completion status.
- Displaying progress through charts and dashboards.
2.3 User Classes and Characteristics
User	Responsibilities
Student	Creates goals, manages tasks and tracks progress.
Admin	Manages users and maintains the application.

Students should have basic knowledge of using a computer or smartphone.
2.4 Operating Environment
- Operating System: Windows, Linux, Android and macOS.
- Frontend: HTML, CSS and JavaScript.
- Backend: Python / Node.js.
- Database: MySQL / MongoDB.
- Browser: Chrome, Edge and Firefox.
- Internet connection is required.
2.5 Design and Implementation Constraints
The application should have a simple interface, secure data storage and mobile-friendly design. Roadmap generation should depend on the student's goals, deadlines and available study time.
2.6 User Documentation
The system will provide basic instructions for registration, creating goals, managing weekly tasks and tracking progress.
2.7 Assumptions and Dependencies
- Students have an active internet connection.
- Users provide correct academic goals and deadlines.
- Database and web server are available.
- Roadmap generation depends on the information provided by students.
3. Functional Requirements
3.1 System Features
Feature 1: Student Registration and Login

Allows students to create accounts and log in using their credentials. The system validates the details and displays the dashboard or an error message.
- Input: Name, email and password.
- Priority: High.
Feature 2: Academic Goal Management

Allows students to create, edit and delete academic goals by entering the goal name, subject and target date.
- Input: Goal name, subject and deadline.
- Output: List of academic goals.
- Priority: High.
Feature 3: Automatic Roadmap Generation

Generates a study roadmap by dividing a major academic goal into smaller milestones according to the deadline and available study time.
- Input: Goal, deadline and study time.
- Output: Study roadmap with milestones.
- Priority: High.
Feature 4: Weekly To-Do List

Creates weekly study tasks based on the selected roadmap and milestones.
- Input: Goals and milestones.
- Output: Weekly study task list.
- Priority: High.
Feature 5: Progress Tracking

Allows students to mark tasks as completed or pending. The system calculates overall progress and displays it using charts and percentages.
- Input: Task completion status.
- Output: Progress report.
- Priority: High.

3.2 Use Case Specifications
Use Case: Create Study Plan
- Actor: Student.
- Pre-condition: Student must be logged in.
Main Flow:
1. Student logs into the application.
2. Creates an academic goal.
3. Enters the deadline and available study time.
4. System generates a study roadmap.
5. System creates milestones and weekly tasks.
6. Student updates task completion status.
Post-condition: Study plan is saved and progress can be tracked.


4. External Interface Requirements
4.1 User Interfaces
The application will provide login, registration, dashboard, goal creation, roadmap, weekly task and progress tracking screens. The interface should be simple and user-friendly.
4.2 Hardware Interfaces
The application supports desktop computers, laptops, smartphones, tablets, keyboards and touchscreens.
4.3 Software Interfaces
The system will interact with web browsers, backend servers, database management systems and chart libraries.
4.4 Communication Interfaces
The application will use HTTP/HTTPS for communication and JSON format for data exchange.

5. Non-Functional Requirements
5.1 Performance Requirements
The application should load quickly and generate study roadmaps without unnecessary delays.
5.2 Security Requirements
Student login details and personal information should be protected from unauthorized access.
5.3 Reliability Requirements
The system should work properly and store student goals and progress without data loss.
5.4 Usability Requirements
The application should have a simple interface that students can use without technical knowledge.
5.5 Maintainability
The application should be easy to update, modify and repair.
5.6 Scalability
The system should support an increasing number of students, goals and study tasks.
5.7 Portability
The application should work on different operating systems and devices through modern web browsers.

6. System Models
6.1 Use Case Diagram
It represents the interaction between students and the application. Main activities include registration, login, creating goals, generating roadmaps, viewing weekly tasks and tracking progress.
6.2 Data Flow Diagram (DFD)
It shows how information moves through the system.

Basic Data Flow:
Student

Study Planner System

Database

Progress Dashboard


6.3 Sequence Diagram
It represents the order of communication between different components.

Basic Sequence:

Student → Login Page → Application Server → Database → Roadmap Generator → Student Dashboard.

7. Data Requirements
7.1 Data Description
The system stores student details, academic goals, milestones, tasks and progress information.

Important data fields include:
- Student ID – Integer.
- Student Name – String.
- Email – String.
- Goal ID – Integer.
- Goal Name – String.
- Milestone ID – Integer.
- Task ID – Integer.
- Due Date – Date.
- Task Status – Completed / Pending.
The system validates required fields, email formats and date values.
7.2 Database Requirements
The database will contain the following tables:
- Students – Stores student details.
- Goals – Stores academic goals.
- Milestones – Stores smaller targets.
- Tasks – Stores weekly study tasks.
- Progress – Stores task completion information.
Primary keys and foreign keys will maintain relationships between tables.

8. Quality Attributes
The system should maintain the following quality attributes:
- Correctness: Generates proper study plans.
- Efficiency: Performs operations quickly.
- Flexibility: Allows modification of goals and schedules.
- Reusability: Allows reuse of common components.
- Testability: Makes system testing easier.

9. Constraints and Risks
Constraints:
- Active internet connection is required.
- System depends on server and database availability.
- Roadmap generation depends on correct user inputs.
Possible Risks:
- Server or database failure.
- Loss of student information.
- Unauthorized account access.
- Incorrect study schedules.
- Students may not update their task status regularly.

10. Acceptance Criteria
The project will be accepted when:
- Students can register and log in successfully.
- Students can create and manage academic goals.
- The system generates study roadmaps and milestones.
- Weekly to-do lists are generated correctly.
- Students can update task status.
- Progress is displayed through charts or percentages.
- Student information is stored properly.
- The application works on desktop and mobile browsers.

11. Appendices
Glossary:
- Student: Person using the application.
- Academic Goal: Learning target to be achieved.
- Roadmap: Planned steps to achieve a goal.
- Milestone: Smaller target within a larger goal.
- To-Do List: List of tasks to complete.
- Progress Tracking: Monitoring completed and pending activities.
- Dashboard: Main screen showing goals, tasks and progress.