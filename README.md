📌 Event Management System

An Event Management System where users can register/login, view upcoming events, and book tickets. Admins can add/manage events to keep the system up to date.

# 🚀 Tech Stack

* Frontend: React (Vite) + Tailwind CSS
* Backend: Spring Boot (REST APIs)
* Database: MySQL
* Middleware: Axios (API integration), JWT (for authentication)


✨ Features

# User

* Register & Login
* View upcoming events
* Book tickets online
* View booked tickets

# Admin

* Add new events
* Update or delete events
* View all bookings


# 📂 Project Structure

Event-Management-System/
│
├── frontend/                      # React + Tailwind
│   ├── src/
│   │   ├── index.jsx
│   │   ├── App.jsx
│   │   ├── index.css
│   │   ├── /components
│   │   ├── /pages
│   │   └── /api
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── backend/                       # Spring Boot
│   ├── src/main/java/com/eventmgmt
│   │   ├── controller/
│   │   ├── model/
│   │   ├── repository/
│   │   ├── service/
│   │   └── EventManagementApplication.java
│   ├── src/main/resources
│   │   ├── application.properties
│   │   ├── schema.sql
│   │   └── data.sql
│   └── pom.xml
│
└── database/                      # MySQL scripts
    ├── users.sql
    ├── events.sql
    ├── tickets.sql
    └── registrations.sql
