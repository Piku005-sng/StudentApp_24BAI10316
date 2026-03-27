# Student Management System (Java + MySQL)

A simple command-line Student Management System built with Java and MySQL.

## Features

- Add student
- View all students
- Search student by ID
- Update student details
- Delete student

## Project Structure

- `StudentApp.java`: Main Java source file
- `mysql-connector-j-9.6.0.jar`: MySQL JDBC driver

## Prerequisites

Install the following before running:

1. Java JDK 8 or higher
2. MySQL Server 8+
3. MySQL JDBC connector JAR (already present in this project)

## Database Setup

Open MySQL and run:

```sql
CREATE DATABASE IF NOT EXISTS student_db;
USE student_db;

CREATE TABLE IF NOT EXISTS students (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT NOT NULL
);
```

### Create/Grant App User (Recommended)

Instead of using root, create a dedicated user:

```sql
CREATE USER IF NOT EXISTS 'student_app_user'@'localhost' IDENTIFIED BY 'change_me';
GRANT ALL PRIVILEGES ON student_db.* TO 'student_app_user'@'localhost';
FLUSH PRIVILEGES;
```

If you use a different username/password, update these constants in `StudentApp.java`:

- `URL`
- `USER`
- `PASSWORD`

Current values in code:

- URL: `jdbc:mysql://localhost:3306/student_db`
- USER: `student_app_user`
- PASSWORD: `change_me`

## How to Compile and Run

Run these commands from the project folder.

### macOS / Linux

```bash
javac -cp .:mysql-connector-j-9.6.0.jar StudentApp.java
java -cp .:mysql-connector-j-9.6.0.jar StudentApp
```

### Windows (Command Prompt)

```bat
javac -cp .;mysql-connector-j-9.6.0.jar StudentApp.java
java -cp .;mysql-connector-j-9.6.0.jar StudentApp
```

## Menu Options

When the app starts, select:

1. Add Student
2. View Students
3. Search Student
4. Update Student
5. Delete Student
6. Exit

## Common Troubleshooting

### 1) Access denied for user

Error example:

`java.sql.SQLException: Access denied for user 'root'@'localhost' (using password: YES)`

Fix:

1. Make sure `USER` and `PASSWORD` in `StudentApp.java` match an existing MySQL account.
2. Ensure that account has privileges on `student_db`.
3. If testing with root, verify root password and authentication method in MySQL.
4. Recompile after changing credentials.

### 2) No suitable driver / ClassNotFound

Cause: JDBC JAR not included in classpath.

Fix: Use the exact compile/run commands shown above.

### 3) Table not found

Cause: `students` table not created.

Fix: Run the SQL setup section again.

## Notes

- Keep credentials secure; avoid hardcoding passwords in production apps.
- You can improve this project by reading DB credentials from environment variables.
