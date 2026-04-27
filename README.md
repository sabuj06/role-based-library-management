## 📚 Role-Based Library Management System

A Laravel 12-based web application that implements a secure role-based access control system for managing students and books. The system differentiates between Admin and Student roles, ensuring proper access and functionality for each user type.

### 🔑 Key Features

* Role-based authentication (Admin & Student)
* Admin dashboard to manage students and books
* Student panel to view personal records
* Automated email system that sends randomly generated login credentials to students
* Secure password handling and authentication system

### 🛠️ Tech Stack

* Laravel 12
* PHP
* MySQL
* Blade (Frontend)

### 🚀 Setup Instructions

1. Clone the repository
2. Run `composer install`
3. Copy `.env.example` to `.env`
4. Configure database and mail settings
5. Run `php artisan key:generate`
6. Run `php artisan migrate`
7. Start server: `php artisan serve`

### 📌 Notes

* Ensure mail configuration is set correctly for email functionality
* `.env` file is not included for security reasons

---

✨ This project demonstrates practical implementation of role-based access control, CRUD operations, and email automation using Laravel.
