# 🛒 Pepsi Product Management System

## 📌 Overview

A simple e-commerce web application for managing beverage products (Pepsi), including product browsing, ordering, and admin dashboard.

---

## 🚀 Tech Stack

* **Backend:** PHP (Custom MVC Architecture)
* **Frontend:** HTML, CSS, JavaScript
* **Database:** MySQL
* **Server:** XAMPP (Apache + MySQL)

---

## 🏗 Architecture

* Built with **custom MVC pattern**
* Separation of concerns:

  * Controller: Handle business logic
  * Model: Handle database operations
  * View: UI rendering

---

## ✨ Features

### 👤 User

* Register / Login
* Browse products
* Place orders
* View order history

### 🔑 Admin

* Dashboard statistics (users, products, orders)
* Manage products (CRUD)
* Manage orders (update status)
* Manage users & contacts

### 📦 Product & Order

* Product details (image, ingredients, nutrition info)
* Order tracking (pending → confirmed → delivered)

### 🔎 Others

* Product search
* Contact form

---

## 🗄 Database

Main tables:

* `user`
* `products`
* `orders`
* `contact`

✔ Uses **prepared statements** to prevent SQL Injection
✔ Session-based authentication & role-based authorization

---

## ⚙️ Installation

1. Clone project:

```bash
git clone <your-repo-link>
```

2. Import database:

* Use file: `project_pepsi.sql`

3. Run with XAMPP:

* Start Apache & MySQL
* Open: `http://localhost/...`

---

## 💡 Highlights

* Built full-stack system using **custom MVC architecture**
* Implemented authentication & role-based access
* Designed and managed relational database
* Structured code for scalability and maintainability

---

## 📷 Demo

![alt text](<Screenshot 2026-03-20 165031.png>)
![alt text](<Screenshot 2026-03-20 165039.png>) !
![alt text](<Screenshot 2026-03-20 165100.png>)
![alt text](<Screenshot 2026-03-20 165423.png>) !
![alt text](<Screenshot 2026-03-20 165121.png>)![alt text](<Screenshot 2026-03-20 165134.png>) !

## 👤 Author

Nguyễn Thị Hoài Linh
