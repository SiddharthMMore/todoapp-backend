# Todo App Backend

A RESTful API backend for a task management application built with Express.js and MongoDB.

## Features

- 🔐 **Authentication** - JWT-based user registration and login
- 📋 **Task Management** - Full CRUD operations for tasks
- 🔍 **Search & Filter** - Search tasks by title/description, filter by status
- 📄 **Pagination** - Server-side pagination with sorting
- 📎 **File Upload** - Image upload support for tasks (max 2MB)
- 📖 **API Documentation** - Interactive Swagger UI documentation

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js 5
- **Database**: MongoDB (Mongoose ODM)
- **Authentication**: JWT (jsonwebtoken)
- **Password Hashing**: bcryptjs
- **File Upload**: Multer
- **Logging**: Morgan with rotating file streams
- **Documentation**: Swagger (OpenAPI 3.0)

## Prerequisites

- Node.js 18+
- MongoDB Atlas account (or local MongoDB instance)

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the example environment file and fill in your values:

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

```env
PORT=3000
MONGODB_USERNAME=your_mongodb_username
MONGODB_PASSWORD=your_mongodb_password
JWT_SECRET=your_secure_jwt_secret
CORS_ORIGIN=http://localhost:3001
```

| Variable | Description | Required |
|----------|-------------|----------|
| `PORT` | Server port | Yes |
| `MONGODB_USERNAME` | MongoDB Atlas username | Yes |
| `MONGODB_PASSWORD` | MongoDB Atlas password | Yes |
| `JWT_SECRET` | Secret key for JWT tokens | Yes |
| `CORS_ORIGIN` | Allowed origin for CORS (defaults to `*`) | No |

> ⚠️ **Important**: Generate a strong, random string for `JWT_SECRET`. Never commit your `.env` file!

### 4. Run the server

**Development mode** (with hot reload):

```bash
npm run dev
```

**Production mode**:

```bash
npm start
```

The server will start on `http://localhost:3000` (or your configured PORT).

## API Documentation

Once the server is running, access the interactive Swagger documentation at:

```
http://localhost:3000/api/docs
```

## API Endpoints

### Authentication

| Method | Endpoint           | Description         |
|--------|-------------------|---------------------|
| POST   | `/api/user/register` | Register a new user |
| POST   | `/api/user/login`    | Login user          |
| POST   | `/api/user/logout`   | Logout user         |

### Tasks

| Method | Endpoint                | Description              |
|--------|------------------------|--------------------------|
| GET    | `/api/tasks`           | Get all tasks (paginated)|
| GET    | `/api/tasks/:id`       | Get task by ID           |
| POST   | `/api/tasks`           | Create a new task        |
| PUT    | `/api/tasks/:id`       | Update a task            |
| DELETE | `/api/tasks/:id`       | Delete a task            |
| POST   | `/api/tasks/:id/upload`| Upload image for task    |
| GET    | `/api/tasks/:id/uploads`| Get task image          |

### Query Parameters (GET /api/tasks)

| Parameter  | Type    | Description                              |
|------------|---------|------------------------------------------|
| page       | number  | Page number (default: 1)                 |
| limit      | number  | Items per page (default: 10)             |
| sortBy     | string  | Field to sort by (e.g., createdAt)       |
| sortOrder  | string  | Sort direction: `asc` or `desc`          |
| status     | string  | Filter by status                         |
| search     | string  | Search in title and description          |

## Project Structure

```
backend/
├── server.js              # Application entry point
├── package.json           # Dependencies and scripts
├── .env.example           # Environment variables template
├── .gitignore             # Git ignore rules
├── public/
│   └── data/
│       └── uploads/       # Uploaded images
├── log/                   # Access logs (auto-generated)
└── src/
    ├── classes/
    │   └── CustomErrorClass.js
    ├── config/
    │   └── db.js          # MongoDB connection
    ├── controllers/
    │   ├── authController.js
    │   ├── errorController.js
    │   └── taskController.js
    ├── middlewares/
    │   └── auth.js        # JWT authentication middleware
    ├── models/
    │   ├── task.js        # Task schema
    │   └── user.js        # User schema
    ├── routes/
    │   ├── auth.js        # Auth routes with Swagger docs
    │   └── task.js        # Task routes with Swagger docs
    └── utils/
        └── swagger.js     # Swagger configuration
```

## Task Status Values

Tasks support the following status values:
- `Pending`
- `In Progress`
- `Completed`

## License

ISC

# todoapp-backend
