🚍 BDU Transport Management System

A web-based Transport Management System developed to manage campus bus operations efficiently.
This system allows administrators to manage buses, routes, schedules, pickup points, and announcements through a secure dashboard.

📌 About The Project

The BDU Transport Management System is designed to simplify transportation management in a university environment.

It provides a centralized platform where administrators can:

Manage buses and drivers

Create and organize routes

Assign schedules to buses

Add pickup points in sequence

Post announcements and alerts

View and search public bus schedules

🛠️ Built With

Backend: PHP (PDO)

Frontend: HTML, CSS, JavaScript

Database: MySQL

Icons: Font Awesome

Server: Apache / Nginx

Development Tools: VS Code, XAMPP/WAMP

✨ Features
🔐 Authentication

Secure Admin Login & Logout

Password hashing

Reset password with token

Role-based access control

🚌 Bus Management

Add / Edit / Delete buses

Assign driver name

Bus status tracking (Active / Maintenance / Inactive)

🛣️ Route Management

Create and manage routes

Add and reorder pickup points

Route description support

⏰ Schedule Management

Assign buses to routes

Set departure and arrival times

Define operating days

Group schedules by route

📢 Announcements

Create Info / Warning / Alert messages

Activate / deactivate announcements

Public announcement display
TRANSPORT/
│
├── admin/
│   ├── announcements.php
│   ├── buses.php
│   ├── dashboard.php
│   ├── routes.php
│   ├── route_stops.php
│   ├── schedules.php
│
├── config/
│   └── db_connect.php
│
├── includes/
│   ├── header.php
│   └── footer.php
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── database.sql
├── index.php
├── schedules.php
└── README.md
🗄️ Database Setup
1️⃣ Create Database
CREATE DATABASE transport_db;
2️⃣ Import Database

Import the database.sql file using:

phpMyAdmin

MySQL Workbench

Command line

3️⃣ Configure Database Connection

Edit:

config/db_connect.php

Update your credentials:

$host = "localhost";
$dbname = "transport_db";
$username = "root";
$password = "";
🚀 How To Run
Using XAMPP / WAMP

Move project folder to:

htdocs/

Start Apache & MySQL

Open browser:

http://localhost/transport/
🔒 Security Features

Password hashing using password_hash()

Password verification using password_verify()

PDO prepared statements (SQL Injection protection)

Session-based access control

XSS prevention using htmlspecialchars()

📈 Future Improvements

Student & Driver user roles

Public REST API

Email/SMS notifications

Mobile responsive enhancement

Analytics dashboard

Online seat booking system

👨‍💻 Author

Getaneh tesfaye 
informatin system Student
2026
📄 License

This project is developed for academic purposes.
Free to use for learning and modification.
