
# Smart Attendance Management System 🎓

A Java-based Attendance Management System that helps teachers manage student attendance easily. The system stores student details, records attendance, and calculates attendance percentages using MySQL.

## 🚀 Features

- Student details management
- Teacher/Admin attendance management
- Record student attendance
- Calculate attendance percentage
- View attendance records
- MySQL database integration
- JDBC connectivity

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Programming Language | Java |
| Database | MySQL |
| Database Connectivity | JDBC |
| IDE | Eclipse / VS Code |
| Database Tool | MySQL Workbench |

## 📁 Project Structure

```text
Attendance-Management-System/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── model/
│   │   │   ├── dao/
│   │   │   ├── service/
│   │   │   └── main/
│
├── database/
├── README.md
```

## 🗄️ Database Design

| Table | Description |
|---|---|
| Students | Stores student details |
| Attendance | Stores attendance records |
| Teachers | Stores teacher details |

## 🔄 Attendance Calculation

Attendance percentage is calculated using:

Attendance Percentage = (Present Days / Total Working Days) × 100

## ⚙️ How to Run Locally

1. Clone the repository.

```bash
git clone https://github.com/maheshbabu18911/attendance-management-system.git
```

2. Open the project in Eclipse or VS Code.

3. Create a MySQL database.

```sql
CREATE DATABASE attendance_db;
```

4. Configure your MySQL username and password.

5. Run the Java application.

## 👨‍💻 Author

**Mahesh B**

- B.E. Electronics and Communication Engineering
-  GitHub: https://github.com/maheshbabu18911
