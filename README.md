# User & Roles Managment System

This repository contains backend and frontend application designed to manage **users** and their associated **roles**.  
The backend demonstrates how to set up a **RESTful API** where users can be created with multiple roles (e.g., Author, Editor, Subscriber, Administrator), validated, and fetched from the database with optional filters.

The frontend is the React application that interacts with the **Backend API**.  
It allows creating users with multiple roles and listing them.

---

## 📋 Requirements

Before you begin, make sure the following software is installed on your machine:

- **PHP 8.2 or higher**  
  Laravel 11 requires modern PHP features such as enums and attributes, which are only available in PHP 8+.  

- **Composer**  
  This is the dependency manager for PHP that installs Laravel’s core packages and libraries.  

- **MySQL or MariaDB**  
  Used as the database engine to persist users, roles, and their relationships.  

- **Node.js & NPM (optional, for frontend)**  
  - React 18 → Node.js >= 16.8.0
  If you plan to build a React frontend to consume this API, you’ll need Node.js v18+ for React 18.  

---

**Clone the repository**  
   ```bash
   git clone https://github.com/gopalsharma01/user-roles-managment-system.git
   cd user-roles-managment-system
   ```

## ➤ Backend Setup

### ⚙️ Installation Steps

1. **Backend repo**  
   ```bash
   cd backend
   ```

2. **Install PHP dependencies**  
   ```bash
   composer install
   ```

3. **Environment configuration**  
   ```bash
   cp .env.example .env
   ```
   Update `.env` with your database details.

   ```bash
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=
   DB_USERNAME=
   DB_PASSWORD=
   ```

4. **Add API KEY in .env**
   ```bash
   API_KEY=
   ```
   same value use in frontend react

5. **Generate an application key**  
   ```bash
   php artisan key:generate
   ```

6. **Run database migrations**  
   ```bash
   php artisan migrate
   ```

### 🚀 Running the Application

Start the Laravel development server:  
```bash
php artisan serve
```

The app will be available at:  
```
http://127.0.0.1:8000
```

---


## ➤ Frontend Setup

### ⚙️ Installation

1. **Frontend Repo**
   ```bash
   cd frontend
   ```

2. **Environment configuration**  
  Create a `.env` file in the root of your React project:

  ```env
  # API Base URL
  REACT_APP_API_URL=http://127.0.0.1:8000/api
  REACT_APP_API_KEY=
  ```

3. **Install dependencies**
   ```bash
   npm install
   ```

> ⚠️ Make sure the Laravel backend is running on the same URL as defined above and use same API_KEY.


### 🚀 Run the Application

Start the React development server:
```bash
npm start
```

The app will run at:
```
http://localhost:3000
```

---

## 📌 API Endpoints

### ➤ Create a User
- **Route:** `POST /api/users`  
- **Body Example:**
  ```json
  {
    "full_name": "Mark Jerks",
    "email": "mark@example.com",
    "roles": [1, 3]
  }
  ```

### ➤ Get All Users
- **Route:** `GET /api/users`  

### ➤ Get All Roles
- **Route:** `GET /api/roles`  

### ➤ Get Users by Role
- **Route:** `GET /api/users?role=2`  

---

## ✅ Roles Available

- **Author**  
- **Editor**  
- **Subscriber**  
- **Administrator**  

---

## 🔒 Notes on Security

- All inputs are validated.  
- Many-to-many relationships are managed via Eloquent `belongsToMany` in backend.  
- Future security can be added via Laravel Sanctum, Passport, or JWT.  

---


## 📌 Frontend Features

- User creation form (Full Name, Email, Roles)
- Role multi-select dropdown
- Validation error messages displayed on form
- List of users fetched from API
- Filtering users by role

---

## 🏁 Summary

### Backend

This README walks you through setting up a backend project, configuring the environment, running migrations, serving the app, and testing API endpoints.

### Frontend

1. Install dependencies with `npm install`  
2. Set API base URL in `.env`  
3. Start React app with `npm start`  
4. Make sure Laravel backend is running  

Now your React frontend and Laravel backend are fully connected 🚀