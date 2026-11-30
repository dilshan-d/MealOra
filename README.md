# 🍔 Food Delivery Platform

A modern food ordering and delivery platform that connects customers, restaurants, and delivery riders through a unified digital ecosystem.

The platform allows customers to discover restaurants, explore food menus, place orders, make payments, and track deliveries.

## 🚀 Technology Stack

| Component | Technology |
|---|---|
| Mobile Application | Flutter & Dart |
| Web Application | React & JavaScript |
| Backend | Node.js & Express.js |
| Database | PostgreSQL |
| API Architecture | REST API |
| Authentication | JWT |
| Version Control | Git & GitHub |

## 📁 Project Structure

```text
FoodDelivery/
│
├── mobile/             # Flutter mobile application
│
├── web/                # React web application
│
├── backend/            # Node.js & Express REST API
│
├── database/           # PostgreSQL scripts and migrations
│
├── .gitignore
└── README.md
```

## ✨ Features

### 👤 Customer
- User registration and login
- Browse restaurants
- Explore food categories and menus
- Search restaurants and food items
- Shopping cart management
- Place and manage orders
- Multiple payment options
- Track delivery status
- Rate and review restaurants

### 🏪 Restaurant Management
- Restaurant profile management
- Food and menu management
- Manage incoming orders
- Update food availability
- Track order progress

### 🛵 Delivery Management
- Delivery rider registration
- Order assignment
- Manage delivery status
- Customer delivery information
- Delivery tracking

### ⚙️ Administration
- Manage customers
- Manage restaurants
- Manage delivery riders
- Monitor orders
- Manage food categories
- Platform management

## 🏗️ System Architecture

The mobile and web applications communicate with a centralized backend API.

```text
Flutter Mobile App ──┐
                     │
                     ├── Node.js + Express API
                     │             │
React Web App ───────┘             │
                                   ▼
                              PostgreSQL
```

## 🛠️ Prerequisites

Install the following tools before development:

- Flutter SDK
- Dart SDK
- Node.js and npm
- PostgreSQL
- Git
- Visual Studio Code

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/food-delivery.git
cd food-delivery
```

### 2. Mobile Application

```bash
cd mobile
flutter pub get
flutter run
```

### 3. Web Application

```bash
cd web
npm install
npm run dev
```

### 4. Backend API

```bash
cd backend
npm install
npm run dev
```

### 5. Database

Create a PostgreSQL database:

```sql
CREATE DATABASE food_delivery_db;
```

Configure the database connection in the backend environment variables.

## 🗄️ Database

PostgreSQL will be used to manage the application's relational data.

Planned database entities:

- Users
- Restaurants
- Categories
- Food Items
- Cart Items
- Orders
- Order Items
- Payments
- Deliveries
- Reviews

## 🔐 Security

Planned security features:

- JWT-based authentication
- Password hashing
- Role-based access control
- Input validation
- Protected API endpoints
- Secure environment configuration

## 📌 Project Status

**Currently in Development**

The initial project structure and technology stack are being established. Features will be implemented incrementally.

## 🎯 Project Goals

- Provide a convenient food ordering experience.
- Support multiple restaurants and delivery riders.
- Develop a scalable backend architecture.
- Enable efficient restaurant and order management.
- Provide reliable delivery tracking.
- Maintain a secure and maintainable codebase.

## 👨‍💻 Built With

Flutter · React · JavaScript · Node.js · Express.js · PostgreSQL

---

**Built with ❤️ using modern technologies.**
