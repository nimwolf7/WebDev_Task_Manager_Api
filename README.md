# WebDev_Task_Manager_Api
# Task Manager API

A RESTful Task Management API built using *Symfony* and *API Platform*, containerized with *Docker*. This project allows users to create, update, complete, and delete tasks through a structured API.

---

## 📁 Project Information

* *Project Folder Name:* task-manager-api
* *Database Name:* task_manager_api
* *API Base URL:* http://localhost/api

---

## ⚙️ Requirements

Make sure you have the following installed on your system:

* Docker
* Docker Compose
* Git

---

## 🚀 Setup Instructions

Follow the steps below to set up and run the project locally:

### 1. Clone the Repository

git clone <your-repository-url>
cd task-manager-api

---

### 2. Build and Start Docker Containers

docker-compose up -d --build

Check if containers are running:

docker ps

---

### 3. Install Symfony Dependencies

docker exec -it task-manager-api-php composer install

---

### 4. Configure Environment Variables

Make sure your .env file contains the correct database configuration:

env
DATABASE_URL="mysql://root:password@db:3306/task_manager_api"

---

### 5. Create Database

docker exec -it task-manager-api-php php bin/console doctrine:database:create

---

### 6. Run Database Migrations

docker exec -it task-manager-api-php php bin/console doctrine:migrations:migrate

---

## 📦 API Platform & Documentation

Once the containers are running, open your browser and go to:

http://localhost/api

This page displays the *API documentation*, available endpoints, request formats, and testing tools.

---

## 🔌 API Endpoints

| Method | Endpoint             | Description            |
| ------ | -------------------- | ---------------------- |
| POST   | /tasks               | Create a new task      |
| PATCH  | /tasks/{id}          | Update a task          |
| PATCH  | /tasks/{id}/complete | Mark task as completed |
| DELETE | /tasks/{id}          | Delete a task          |

---

## 🗃 Task Entity Fields

* id – integer (auto-generated)
* title – string
* description – text
* isCompleted – boolean (default: false)
* createdAt – datetime (default: current timestamp)

---

## 🎥 Video Demonstration Checklist

* Docker containers running
* API documentation at /api
* POST, PATCH, DELETE operations shown

---

## 📌 Notes

* Ensure Docker is running before executing any commands.
* Stop containers using:

docker-compose down

---
