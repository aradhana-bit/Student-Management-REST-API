<h1 align="center">Student Management REST API</h1>

<p align="center">
  A beginner-friendly RESTful API built with Node.js and Express.js to create, retrieve, update and delete student records.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-yellow?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-Runtime-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express.js-4.x-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js">
  <img src="https://img.shields.io/badge/Postman-API_Testing-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman">
</p>

---

## Overview

Student Management REST API is a backend application developed as part of the Web Development III (Node.js and Express.js) Lab Assignment 2.

The API provides endpoints to manage student records through standard HTTP methods. It uses an in-memory JavaScript array for storing student data, so a separate database is not required.

## Key Features

- Create new student records.
- Retrieve all students or a student by ID.
- Update one or more fields of an existing student.
- Delete student records.
- Validate student details and request parameters.
- Return appropriate HTTP status codes and JSON responses.
- Log incoming requests using custom Express middleware.
- Test API operations using the included Postman collection.

## Technology Stack

<p>
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express.js-Web_Framework-000000?style=flat-square&logo=express&logoColor=white" alt="Express.js">
  <img src="https://img.shields.io/badge/JSON-Data_Format-000000?style=flat-square&logo=json&logoColor=white" alt="JSON">
  <img src="https://img.shields.io/badge/Postman-API_Testing-FF6C37?style=flat-square&logo=postman&logoColor=white" alt="Postman">
  <img src="https://img.shields.io/badge/npm-Package_Manager-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm">
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub">
</p>

## Project Structure

```text
Student-Management-REST-API/
├── data/
│   └── students.js
├── middleware/
│   └── logger.js
├── routes/
│   └── studentRoutes.js
├── Student_Management_API.postman_collection.json
├── app.js
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) installed on your system.
- npm (included with Node.js).
- [Postman](https://www.postman.com/) for testing API endpoints (optional).

### Installation

1. Clone the repository:

```bash
git clone https://github.com/aradhana-bit/Student-Management-REST-API.git
```

2. Open the project directory:

```bash
cd Student-Management-REST-API
```

3. Install the dependencies:

```bash
npm install
```

## Running the Project

Start the server:

```bash
npm start
```

For development with automatic server restarts:

```bash
npm run dev
```

The server runs at:

```text
http://localhost:3000
```

The root endpoint can be used to check whether the API is running:

```http
GET /
```

## API Endpoints

| Method | Endpoint | Description | Success Status |
|:---:|---|---|:---:|
| GET | `/students` | Retrieve all students | 200 |
| GET | `/students/:id` | Retrieve a student by ID | 200 |
| POST | `/students` | Create a new student | 201 |
| PUT | `/students/:id` | Update one or more student fields | 200 |
| DELETE | `/students/:id` | Delete a student | 200 |

### Create a Student

Send a `POST` request to `/students` with the following JSON body:

```json
{
  "name": "Kabir Joshi",
  "age": 20,
  "course": "Web Development",
  "email": "kabir.joshi@example.com"
}
```

All four fields are required. The age must be a positive integer.

### Update a Student

Send a `PUT` request to `/students/:id`. Include one or more valid fields:

```json
{
  "course": "Advanced Web Development",
  "age": 21
}
```

### HTTP Status Codes

| Status Code | Meaning |
|:---:|---|
| 200 | Request completed successfully |
| 201 | Student record created |
| 400 | Invalid or missing input |
| 404 | Student or route not found |
| 500 | Internal server error |

## Postman API Testing

The repository includes `Student_Management_API.postman_collection.json` with ready-to-use requests.

1. Start the server using `npm start`.
2. Open Postman.
3. Import the Postman collection from the project directory.
4. Run the requests to create, retrieve, update and delete student records.
5. Test invalid input and non-existent student IDs to verify error responses.

## Concepts Implemented

- Node.js runtime and Express.js application setup.
- REST API design and HTTP methods.
- CRUD (Create, Read, Update and Delete) operations.
- Express Router for modular route handling.
- Custom middleware for request logging.
- JSON request and response handling.
- Input validation and error handling.
- HTTP status codes.
- API testing with Postman.

## Project Objectives

- Understand backend development using Node.js and Express.js.
- Build RESTful endpoints for managing student data.
- Implement CRUD operations with structured routing.
- Practice middleware, validation and error handling.
- Test API requests and responses using Postman.

## Purpose

This project demonstrates the fundamentals of building and testing a REST API with Express.js. It is designed as a learning project for understanding backend development and RESTful communication.

**Note:** Student records are stored in an in-memory JavaScript array. Any changes made to the records are reset when the server restarts. No database is connected in this version.

---

<p align="center">
  Developed as part of Web Development III
  <br>
  <a href="https://github.com/aradhana-bit">GitHub Profile</a>
</p>
