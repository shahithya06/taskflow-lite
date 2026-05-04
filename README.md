# 🚀 TaskFlow Lite API

![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-modern-green)

A lightweight RESTful Task Management API built with FastAPI, showcasing CRUD operations, clean architecture, and backend fundamentals.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Motivation](#motivation)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [API Examples](#api-examples)
- [Configuration](#configuration)
- [Roadmap](#roadmap)

---

## 📖 Overview

TaskFlow Lite is a minimal task management API that allows users to create, update, retrieve, and delete tasks. It follows a modular structure inspired by modern backend frameworks like Laravel.

---

## 💡 Motivation

This project was built to:
- Practice backend API development concepts  
- Understand clean architecture and modular design  
- Simulate real-world CRUD operations in a production-style API  

---

## ✨ Features

- ✅ Create, read, update, delete tasks  
- ✅ SQLite database (zero setup)  
- ✅ Modular architecture (models, schemas, DB separation)  
- ✅ Automatic API documentation with Swagger UI  
- ✅ Lightweight and beginner-friendly  

---

Swagger UI:  
http://127.0.0.1:8000/docs

---

## ⚙️ Prerequisites

- Python 3.10+  
- pip  
- Virtual environment (recommended)  

---

## 🛠️ Installation

```bash
# Clone the repo
git clone https://github.com/your-username/taskflow-lite-api.git

# Navigate into project
cd taskflow-lite-api

# Create virtual environment
python -m venv venv

# Activate environment (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
▶️ Usage
uvicorn main:app --reload

Open in browser:
http://127.0.0.1:8000/docs

🔍 API Examples
Create Task
POST /tasks
{
  "title": "Learn FastAPI",
  "description": "Build first API project"
}
Get All Tasks
GET /tasks
Update Task Status
PUT /tasks/{task_id}?status=completed
Delete Task
DELETE /tasks/{task_id}
⚙️ Configuration

No external configuration required.

Database:
SQLite (tasks.db auto-created)

🗺️ Roadmap
🔐 Add basic authentication (JWT)
🔎 Add filtering & search
🌐 Deploy to cloud (Render / Railway)
