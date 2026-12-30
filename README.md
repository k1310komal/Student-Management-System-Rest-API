# Student Management System – REST API

A beginner-friendly **Student Management REST API** developed using Python and FastAPI. This application allows users to manage student records through RESTful API endpoints, including creating, retrieving, updating, partially updating, and deleting student information.

The application also uses **Docker** for containerization, making it easier to package and run the application in a consistent environment.

## Project Overview

The Student Management System provides API endpoints to manage student information such as:

- Student ID
- Student Name
- Age
- Email Address

It uses a Python dictionary as temporary storage to maintain student records.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.11 | Backend programming |
| FastAPI | REST API development |
| Pydantic | Data validation |
| Uvicorn | ASGI server |
| Docker | Application containerization |

## Features

- Add new student records.
- Retrieve all student details.
- Retrieve an individual student using Student ID.
- Update complete student information.
- Partially update student information.
- Delete student records.
- Validate student input using Pydantic.
- Handle errors using HTTPException.
- Run the application inside a Docker container.

## API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/students` | Retrieve all students |
| GET | `/students/{student_id}` | Retrieve student by ID |
| POST | `/students` | Add a new student |
| PUT | `/students/{student_id}` | Update student details |
| PATCH | `/students/{student_id}` | Partially update student details |
| DELETE | `/students/{student_id}` | Delete student record |

## Project Structure

```text
Student_Management_System/
│
├── main.py
├── requirements.txt
├── Dockerfile
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Student_Management_System
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
uvicorn main:app --reload
```

### 5. Access API Documentation

Open your browser and visit:

```text
http://127.0.0.1:8000/docs
```

FastAPI provides interactive Swagger documentation to test all API endpoints.

## Docker Implementation

This project includes a Dockerfile to package the application and its dependencies into a Docker image.

### Build Docker Image

```bash
docker build -t student-management-api .
```

### Run Docker Container

```bash
docker run -d -p 8000:8000 --name student-container student-management-api
```

### Check Running Containers

```bash
docker ps
```

### Access the Application

```text
http://localhost:8000/docs
```

## API Testing

The API endpoints can be tested using:

- FastAPI Swagger UI
- Postman
- Browser (for GET requests)

## Learning Outcomes

Through this project, I gained practical knowledge of:

- Building RESTful APIs using FastAPI.
- Understanding HTTP methods and CRUD operations.
- Validating request data using Pydantic.
- Handling API errors and HTTP status codes.
- Running applications using Uvicorn.
- Creating Docker images and running Docker containers.

## Future Enhancements

- Integrate a database such as MySQL or PostgreSQL.
- Implement student authentication.
- Add input validation for partial updates.
- Implement search and filtering functionality.
- Deploy the application to a cloud platform.

## Author

**Komal Suresh**

Developed as a hands-on project to strengthen my knowledge of Python backend development, REST APIs, and Docker containerization.

---

**Technologies:** Python | FastAPI | Pydantic | Uvicorn | Docker
