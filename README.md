 🎓 EduTrack – Student Management Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Spring%20Boot-Framework-brightgreen?style=for-the-badge&logo=springboot">
  <img src="https://img.shields.io/badge/Java-Backend-orange?style=for-the-badge&logo=java">
  <img src="https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql">
  <img src="https://img.shields.io/badge/REST%20API-Integration-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JS-purple?style=for-the-badge">
</p>

 📌 Project Overview

**EduTrack** is a full-stack **Student Management Dashboard** built using **Spring Boot, REST APIs, MySQL, Thymeleaf, HTML, CSS, and JavaScript**.

The application helps students manage their academic information through an interactive dashboard where they can:

- Register and log in
- View profile details
- Access courses
- Track grades
- Receive notifications

This project demonstrates **full-stack web development, REST API integration, database connectivity, and dashboard UI design**.

---

 ✨ Features

✅ Student Signup & Login Authentication  
✅ Student Profile Management  
✅ Course Management  
✅ Grades & Marks Tracking  
✅ Notifications Dashboard  
✅ REST API Integration  
✅ MySQL Database Connectivity  
✅ Responsive & Modern UI  
✅ CRUD Operations

---

 🛠️ Tech Stack

### Backend
- Java
- Spring Boot
- Spring Data JPA
- REST APIs

### Frontend
- HTML
- CSS
- JavaScript
- Thymeleaf

### Database
- MySQL

### Tools
- Spring Tool Suite (STS)
- Postman
- Git & GitHub

---

 📂 Project Structure

```bash
src/main/java/com/student
│── controller
│   ├── StudentController.java
│   ├── ProfileController.java
│   ├── CourseController.java
│   └── NotificationController.java
│
│── entity
│   ├── Student.java
│   ├── Profile.java
│   ├── Course.java
│   ├── Grade.java
│   └── Notification.java
│
│── repository
│
│── service

src/main/resources
│── templates
│   ├── signup.html
│   ├── login.html
│   ├── dashboard.html
│   ├── profile.html
│   ├── courses.html
│   ├── grades.html
│   └── notifications.html
│
│── static
│   └── style.css
```

---

 🚀 API Endpoints

### Student APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/student/save` | Register student |
| GET | `/student/all` | Get all students |
| GET | `/student/{id}` | Get student by ID |
| PUT | `/student/update/{id}` | Update student |
| DELETE | `/student/delete/{id}` | Delete student |

### Profile APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/profile/save` | Save profile |
| GET | `/profile/all` | Get all profiles |
| GET | `/profile/{id}` | Get profile by ID |

### Course APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/course/save` | Add course |
| GET | `/course/all` | Get all courses |

### Grade APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/grade/save` | Add grade |
| GET | `/grade/all` | Get all grades |

### Notification APIs
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/notification/save` | Add notification |
| GET | `/notification/all` | Get notifications |

---

 🖥️ Dashboard Modules

 👤 Student Profile
Displays:
- Student ID
- Address
- Phone
- Gender

 📚 Courses
Displays:
- Course ID
- Course Name

 📊 Grades
Displays:
- Subject
- Marks
- Grade

 🔔 Notifications
Displays:
- Exam Alerts
- Fee Reminders
- Academic Updates

---

 ⚙️ Installation & Setup

### 1 Clone Repository

```bash
git clone https://github.com/your-username/EduTrack-Student-Management-Dashboard.git
```

### 2 Open in STS / Eclipse

Import as:

```text
Existing Maven Project
```

### 3 Configure Database

Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
server.port=8082
```

### 4 Run Application

Run:

```text
Spring Boot App
```

Open:

```text
http://localhost:8082/
```

---



 🎯 Learning Outcomes

This project demonstrates:

- REST API development
- CRUD operations
- Spring Boot MVC architecture
- Database integration
- Frontend & backend integration
- Dashboard UI design
- GitHub project deployment

---


 📜 License

This project is for **educational and learning purposes**.

---

 👨‍💻 Author

**Abhilash Mandojiwar**

GitHub: [Abhilash-0310](https://github.com/Abhilash-0310)

---

<p align="center">
⭐ If you like this project, don't forget to star the repository!
</p>
