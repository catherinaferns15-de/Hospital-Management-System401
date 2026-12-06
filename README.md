
# 🏥 Hospital Management System

## 📌 Project Overview

The Hospital Management System is a web-based application designed to manage patient information efficiently. It allows users to add, view, update, delete, and search patient records.

The application uses HTML, Bootstrap, JavaScript, Java Spring Boot REST API, and a relational database.

## ✨ Features

- Add new patient details
- Display all patient records
- Search patient by ID
- Update patient information
- Delete patient records
- Generate patient admission reports
- Filter reports by date
- Search reports by ailment
- Search reports by doctor
- Responsive user interface
- REST API integration

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- Bootstrap 5
- JavaScript
- Fetch API

### Backend
- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate

### Database
- MySQL / PostgreSQL

### Tools
- VS Code
- IntelliJ IDEA
- Postman
- Git
- GitHub
- Maven

## 📂 Project Structure

```text
Hospital-Management-System/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/demo/
│       │       ├── controller/
│       │       ├── service/
│       │       ├── repository/
│       │       ├── entity/
│       │       └── dto/
│       │
│       └── resources/
│           ├── static/
│           │   ├── index.html
│           │   ├── css/
│           │   └── js/
│           └── application.properties
│
├── screenshots/
├── pom.xml
├── .gitignore
└── README.md
```

## 🗄️ Database Configuration

Configure your database in `application.properties`.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/hospital_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Do not upload actual database passwords to GitHub.

## 🚀 How to Run the Project

### Step 1: Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project

Open the project in VS Code or IntelliJ IDEA.

### Step 3: Configure Database

Create the hospital database and update database credentials.

### Step 4: Install Dependencies

```bash
mvn clean install
```

### Step 5: Run Application

```bash
mvn spring-boot:run
```

### Step 6: Open Browser

```text
http://localhost:8080
```

## 🔗 API Endpoints

| Operation | Method | Endpoint |
|---|---|---|
| Add Patient | POST | `/api/v1/patients` |
| Display Patients | GET | `/api/v1/patients` |
| Get Patient by ID | GET | `/api/v1/patients/{patientId}` |
| Update Patient | PUT | `/api/v1/patients/{patientId}` |
| Delete Patient | DELETE | `/api/v1/patients/{patientId}` |
| Report by Date | GET | `/api/v1/patients/reports/admissions` |
| Report by Ailment | GET | `/api/v1/patients/reports/ailment` |
| Report by Doctor | GET | `/api/v1/patients/reports/doctor` |

## 🌐 Live Demo

**Deployed Application:** 
[Hospital Management System](https://hospitalmanagementsystem-production-726c2ca1.up.railway.app/)

**Platform:** Railway

## 📸 Screenshots

### 1. Home Page

![Home Page](Screenshot 2026-12-03 145734.png)

### 2. Add Patient

![Add Patient](screenshots/add-patient.png)

### 3. Patient Records

![Patient Records](screenshots/patient-records.png)

### 4. Patient Details

![Patient Details](screenshots/patient-details.png)

### 5. Patient Reports

![Patient Reports](screenshots/patient-reports.png)

## 🌐 Live Demo

**Deployment Link:** YOUR_RENDER_URL

## 👩‍💻 Author Details

**Name:** Catherina Alfred Fernandes

**USN:** 4AL25CS401

**Department:** Computer Science and Engineering

**College:** Alva's Institute of Engineering and Technology

---

**Project Title:** Hospital Management System

**Project Type:** Mini Project

**Academic Year:** 2026-2027
