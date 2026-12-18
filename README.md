
# ✈️ VisaVoyage

### Explore More. Worry Less.

VisaVoyage is a travel-tech web application designed to help users discover destinations and explore visa-friendly travel options.

The platform aims to simplify destination discovery by providing information about countries, destinations, visa categories, and estimated travel costs.

---

## 🚀 Project Overview

Planning an international trip can be confusing, especially when travelers need to understand visa requirements and estimated expenses.

VisaVoyage aims to make this process easier through a centralized platform where users can explore destinations and access relevant travel information.

## ✨ Features

- User Registration and Login
- Secure Password Encryption using BCrypt
- JWT-based Authentication
- Country Management
- Destination Management
- Country and Destination Relationship
- RESTful APIs
- DTO-based Request and Response Handling
- Global Exception Handling
- MySQL Database Integration

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- JavaScript
- CSS

### Backend
- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security
- JWT Authentication
- Lombok
- Maven

### Database & Tools
- MySQL
- IntelliJ IDEA
- Postman
- Git & GitHub

## 🏗️ Architecture

VisaVoyage follows a layered backend architecture.

```text
Frontend (React + Vite)
          |
          | HTTP Requests (REST APIs)
          |
          v
Backend (Spring Boot)
          |
          v
     Controller Layer
          |
          v
      Service Layer
          |
          v
    Repository Layer
          |
          v
      MySQL Database
```

## 🔐 Authentication & Security

The backend implements authentication using Spring Security and JWT.

- BCrypt for password hashing.
- JWT generation after successful login.
- JWT authentication filter for validating incoming requests.
- Public access to registration and login endpoints.
- Protected endpoints for authenticated operations.

## 📂 Project Structure

```text
VisaVoyage/
│
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── ...
│
├── docs/
│
├── .gitignore
└── README.md
```

*The structure above represents the intended repository organization. Adjust folder names to match your actual project.*

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users/register` | Register a new user |
| POST | `/api/users/login` | Authenticate user |
| GET | `/api/countries` | Retrieve countries |
| GET | `/api/destinations` | Retrieve destinations |

## 🧠 Key Technical Concepts

While building VisaVoyage, I have been working with:

- Layered architecture (Controller, Service, Repository).
- Entity relationships using JPA.
- DTO pattern for API communication.
- Authentication and authorization using Spring Security.
- JWT-based stateless authentication.
- Centralized exception handling.
- REST API development and testing.

## 🔮 Future Improvements

- User profile management.
- Destination search and filtering.
- Sorting and pagination.
- Role-based authorization (Admin/User).
- Input validation and improved error handling.
- Unit and integration testing.
- Complete frontend-backend integration.
- Deployment and production configuration.

## ⚙️ Current Development Status

VisaVoyage is an ongoing full-stack development project.

The core backend functionality, including country and destination management, user registration, login, and JWT authentication, has been implemented.

Additional features, testing, security improvements, and deployment are planned.

## 👩‍💻 Author

**Sumayla**

B.Tech Computer Science Student

---

⭐ If you find this project interesting, feel free to explore the repository!
