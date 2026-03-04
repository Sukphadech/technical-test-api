# Technical Test -- User API

## Overview

This project implements a simple REST API using FastAPI and SQLite.

Endpoints: - POST /users → Create a new user - GET /users → Retrieve all
users

The API returns JSON responses.

------------------------------------------------------------------------

## Tech Stack

-   FastAPI
-   SQLite
-   SQLAlchemy
-   Pydantic

------------------------------------------------------------------------

## Setup Instructions

### 1. Create Virtual Environment

``` bash
python -m venv env
```

### 2. Activate Environment (Windows)

``` bash
.\env\Scripts\activate
```

### 3. Install Dependencies

``` bash
pip install -r requirements.txt
```

------------------------------------------------------------------------

## Run the Application

``` bash
uvicorn main:app --reload
```

Open in browser: http://127.0.0.1:8000/docs

------------------------------------------------------------------------

## API Endpoints

### Create User

POST /users

Example Body:

``` json
{
  "username": "sukphadech",
  "email": "sukphadech.th@gmail.com"
}
```

### Get Users

GET /users

Example Response:

``` json
[
  {
    "id": 1,
    "username": "sukphadech",
    "email": "sukphadech.th@gmail.com"
  }
]
```

------------------------------------------------------------------------

## Database

The project uses SQLite. The database file `app.db` will be created
automatically on first run.
