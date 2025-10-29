# Task Tracker API

## Overview

The **Task Tracker API** is a modern RESTful backend application built with **Node.js**, **Express**, and **PostgreSQL**. It provides endpoints for managing tasks, authentication, and user data, designed with scalability and clean architecture in mind.

---

## Features

* User authentication and authorization (JWT-based)
* CRUD operations for task management
* Pagination, sorting, and filtering
* Environment-based configuration
* Dockerized setup for easy deployment
* Prisma ORM for database abstraction
* Centralized error handling and validation

---

## Tech Stack

| Component        | Technology              |
| ---------------- | ----------------------- |
| Runtime          | Node.js (ES Modules)    |
| Framework        | Express.js              |
| Database         | PostgreSQL              |
| ORM              | Prisma                  |
| Containerization | Docker + Docker Compose |
| Logging          | Morgan                  |
| Validation       | Custom middleware       |
| Environment      | dotenv                  |

---

## Project Structure

```
Task-Tracker-API/
│
├── prisma/                # Prisma schema and migrations
├── src/
│   ├── controllers/       # Business logic controllers
│   ├── routes/            # API route definitions
│   ├── middlewares/       # Validation and auth middlewares
│   ├── utils/             # Helper and utility functions
│   ├── app.js             # Express app configuration
│   └── server.js          # Application entry point
│
├── .env                   # Environment variables
├── .gitignore             # Ignored files and directories
├── Dockerfile             # Docker build configuration
├── docker-compose.yml     # Docker Compose setup
├── package.json           # Node.js dependencies
└── README.md              # Project documentation
```

---

## Environment Variables

Create a `.env` file in the project root with the following values:

```
PORT=4000
DATABASE_URL=postgresql://postgres:postgres@db:5432/task_tracker_db
JWT_SECRET=your_secret_key_here
```

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Muhamed-Shillua/Task-Tracker-API.git
cd Task-Tracker-API
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run the Application

#### Development mode:

```bash
npm run dev
```

#### Production mode:

```bash
npm run start
```

### 4. Using Docker (Recommended)

```bash
docker-compose up -d --build
```

The API will be available at:

```
http://localhost:4000
```

---

## API Endpoints

| Method | Endpoint           | Description                     |
| ------ | ------------------ | ------------------------------- |
| POST   | /api/auth/register | Register a new user             |
| POST   | /api/auth/login    | Login and receive a JWT         |
| GET    | /api/tasks         | Get all tasks (with pagination) |
| POST   | /api/tasks         | Create a new task               |
| PUT    | /api/tasks/:id     | Update an existing task         |
| DELETE | /api/tasks/:id     | Delete a task                   |

---

## Git Workflow

This project follows **Gitflow** branching strategy:

* `main` → stable production branch
* `develop` → integration branch
* `feature/*` → feature-specific branches

Example:

```bash
git checkout -b feature/setup-project
git add .
git commit -m "Setup initial project structure"
git push origin feature/setup-project
```

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Author

Developed and maintained by **Muhamed Shillua**.
