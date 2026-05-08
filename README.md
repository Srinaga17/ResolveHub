# ResolveHub

## A Web-Based Complaint Management System

ResolveHub is a full-stack web application developed to simplify and manage complaint handling in an organized and transparent way. The system allows users to submit complaints, track their status, and receive updates, while administrators can manage, update, and resolve complaints efficiently.

---

# Abstract

Traditional complaint management methods are often slow, difficult to manage, and lack transparency. ResolveHub provides a modern web-based solution for handling complaints efficiently using centralized data storage, real-time updates, and role-based access control.

The system improves communication between users and administrators while reducing manual workload and improving service quality.

---

# Features

- User Login & Signup
- Complaint Submission
- Complaint Status Tracking
- Admin Dashboard
- Complaint Update & Delete
- Role-Based Access Control
- Notification System
- Responsive User Interface
- CRUD Operations using REST APIs

---

# Technology Stack

## Frontend
- React.js
- Vite
- JavaScript
- CSS

## Backend
- Spring Boot
- Spring Initializr
- REST APIs

## Database
- MySQL

## Tools Used
- Visual Studio Code
- Postman
- GitHub
- Browser DevTools

---

# System Modules

## Authentication Module
- User Login
- User Signup
- Credential Validation
- Logout Functionality

## Complaint Management
Users can:
- Add complaints
- View complaints
- Track complaint status

Admins can:
- View all complaints
- Update complaint status
- Delete complaints

## Dashboard
Displays:
- Total complaints
- Pending complaints
- Completed complaints
- Recent updates

## Notification System
- Add/Update/Delete notifications
- Real-time updates

---

# Database Design

## Users Table

| Field | Type |
|------|------|
| id | INT |
| email | VARCHAR |
| password | VARCHAR |
| role | VARCHAR |

## Complaints Table

| Field | Type |
|------|------|
| id | INT |
| title | VARCHAR |
| description | TEXT |
| status | VARCHAR |
| user_email | VARCHAR |

---

# API Endpoints

## Authentication
- `POST /auth/login`
- `POST /auth/signup`

## Complaints
- `GET /complaints/all`
- `POST /complaints/add`
- `PUT /complaints/update/:id`
- `DELETE /complaints/delete/:id`

## Notifications
- `GET /notifications`
- `POST /notifications`

## Users
- `GET /users`
- `POST /users`

---

# Project Structure

```bash
ResolveHub/
│
├── frontend/
│
├── backend/
│
└── README.md
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/Srinaga17/ResolveHub.git
```

---

## Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Backend Setup

```bash
cd backend
mvn spring-boot:run
```

---

# Advantages

- Organized complaint handling
- Better transparency
- Reduced manual effort
- Centralized data management
- Improved efficiency

---

# Limitations

- Web application only
- Basic notification system
- Manual admin dependency
- Limited advanced features

---

# Future Enhancements

- Priority-based complaints
- Email/SMS notifications
- User feedback system
- Multi-department support
- Analytics dashboard

---

# Security Features

- User Authentication
- Protected Access
- Role-Based Access Control (RBAC)
- Secure Session Handling

---

# Conclusion

ResolveHub is a structured and efficient complaint management platform designed to replace traditional manual complaint handling systems. The project improves transparency, simplifies complaint tracking, and provides an organized solution for both users and administrators.

---

# References

1. React.js Documentation
2. W3Schools
3. Postman Tool

---

# GitHub Repository

https://github.com/Srinaga17/ResolveHub
