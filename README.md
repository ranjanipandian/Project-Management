# 📋 Project Management System

A Java-based application to manage projects, employees, and tasks within an organization. Built using Core Java, JDBC, MySQL, and JUnit for testing.

## 📌 Features
- Create and manage Projects
- Assign Employees to Projects
- Track Tasks across projects
- Search projects and tasks by various criteria
- Exception handling for missing employees and projects
- Unit testing with JUnit

## 🛠️ Tech Stack
- Java (Core Java, OOP, Modules)
- JDBC with MySQL Connector
- JUnit (unit testing)
- MySQL

## 📁 Project Structure
├── src/
│   ├── dao/
│   │   ├── IProjectRepository.java
│   │   └── ProjectRepositoryImpl.java
│   ├── entity/
│   │   ├── Project.java
│   │   ├── Employee.java
│   │   └── Task.java
│   ├── exception/
│   │   ├── ProjectNotFoundException.java
│   │   └── EmployeeNotFoundException.java
│   ├── main/
│   │   └── ProjectApp.java
│   ├── test/
│   │   ├── EmployeeTest.java
│   │   ├── TaskTest.java
│   │   ├── ExceptionTest.java
│   │   └── ProjectTaskSearchTest.java
│   └── util/
│       ├── DBConnUtil.java
│       └── DBPropertyUtil.java
├── lib/
│   └── mysql-connector-j-9.2.0.jar
├── resources/
│   └── db.properties
└── SQL Server Code

## ⚙️ Setup Instructions
1. Clone the repository
2. Import into Eclipse or IntelliJ as a Java project
3. Add `mysql-connector-j-9.2.0.jar` from `lib/` to your build path
4. Run the SQL file in MySQL to set up the database
5. Update `resources/db.properties` with your MySQL credentials
6. Run `ProjectApp.java`

## 🧪 Running Tests
Open any file in `src/test/` and run as JUnit test in your IDE.
