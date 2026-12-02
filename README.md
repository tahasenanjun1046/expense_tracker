# 💰 Expense Tracker V3

### Track your expenses. Understand your spending. Manage your money.

Expense Tracker V3 is a full-stack web application built with **Java, Spring Boot, and MySQL** that helps users manage their daily expenses in one place.

The application provides a simple interface to record, update, view, and delete expenses while keeping financial records organized in a MySQL database.

## ✨ Features

- ➕ Add new expenses
- 📋 View all recorded expenses
- ✏️ Update expense details
- 🔍 Search expenses by ID
- 🗑️ Delete expenses
- 💰 Calculate total expenses
- 📊 View category-wise expense summaries
- ✅ Input validation and error handling
- 🌐 REST API integration
- 💾 Persistent data storage using MySQL

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Backend | Java, Spring Boot |
| Database | MySQL, Hibernate, Spring Data JPA |
| Frontend | HTML, CSS, JavaScript |
| API | REST APIs |
| Build Tool | Maven |
| Tools | VS Code, Git, GitHub, Postman |
| Deployment | Railway |

## 🏗️ Project Architecture

The application follows a layered architecture to keep the code organized and maintainable.

- **Controller:** Handles incoming HTTP requests.
- **Service:** Contains business logic.
- **Repository:** Manages database operations.
- **Model:** Defines expense data entities.
- **DTO:** Transfers data between application layers.
- **Exception:** Handles application errors.
- **Mapper:** Converts between entities and DTOs.

## 🌐 Live Demo

Experience the application:

[**Expense Tracker V3 – Live Application**](https://expense-tracker-production-5356.up.railway.app/)

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/indreshps/expense-tracker.git
cd expense-tracker
```

### 2. Create MySQL Database

```sql
CREATE DATABASE expense_tracker;
```

### 3. Configure Database

Set your MySQL password using the environment variable:

```bash
DB_PASSWORD=your_mysql_password
```

Configure other database environment variables if required.

### 4. Run the Application

```bash
mvnw spring-boot:run
```

### 5. Open in Browser

```text
http://localhost:8080/
```

## 🔌 REST API

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/expenses` | Get all expenses |
| POST | `/api/expenses` | Create an expense |
| PUT | `/api/expenses/{id}` | Update an expense |
| DELETE | `/api/expenses/{id}` | Delete an expense |

*Additional endpoints support expense searching and summaries.*

## 🎯 Project Goal

The goal of this project is to build a practical expense management system while exploring Java backend development, Spring Boot, database integration, REST APIs, and frontend-backend communication.

## 👨‍💻 Author

**Tahasen Anjun**

Built with Java, Spring Boot, and a passion for learning through practical development.

---

⭐ If you find this project useful, consider giving it a star!