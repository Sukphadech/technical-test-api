# Technical Test — User API

## Overview

This project implements a simple REST API using **FastAPI** and **SQLite**.

The API allows users to be created and retrieved from the database.
All responses are returned in **JSON format**.

### Available Endpoints

* **POST /users** — Create a new user
* **GET /users** — Retrieve all users

---

## Tech Stack

* FastAPI
* SQLite
* SQLAlchemy
* Pydantic

---

## Project Structure

```
technical-test-api
│
├─ main.py
├─ database.py
├─ models.py
├─ requirements.txt
├─ README.md
│
└─ sql
   ├─ Q1.sql
   ├─ Q2.sql
   └─ Q3.sql
```

The `sql` directory contains the SQL solutions for the technical test.

---

## Setup Instructions

### 1. Create Virtual Environment

```bash
python -m venv env
```

### 2. Activate Environment (Windows)

```bash
env\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Application

```bash
uvicorn main:app --reload
```

Open the API documentation in your browser:

```
http://127.0.0.1:8000/docs
```

---

## API Endpoints

### Create User

**POST /users**

Example Request Body

```json
{
  "username": "sukphadech",
  "email": "sukphadech.th@gmail.com"
}
```

---

### Get Users

**GET /users**

Example Response

```json
[
  {
    "id": 1,
    "username": "sukphadech",
    "email": "sukphadech.th@gmail.com"
  }
]
```

---

## Database

The project uses **SQLite**.

The database file `app.db` will be automatically created when the application runs for the first time.

---

## SQL Technical Test

SQL solutions for the technical test are located in the `sql` directory.

```
sql/
 ├─ Q1.sql
 ├─ Q2.sql
 └─ Q3.sql
```

Each file contains the answer for the corresponding SQL question.
