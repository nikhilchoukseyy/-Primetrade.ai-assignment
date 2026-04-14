# PrimeTrade Task Manager

PrimeTrade Task Manager is a full-stack REST API project built with a Node.js and Express backend plus a React and Vite frontend. It supports JWT authentication, role-based access control, MongoDB persistence, task CRUD operations, request validation, and Swagger API documentation.

## Project Structure

```text
Primetrade.ai/
├── backend/
└── frontend/
```

## Backend Features

- Express.js REST API under `/api/v1`
- MongoDB with Mongoose models for `User` and `Task`
- JWT authentication with bcrypt password hashing
- Role-based authorization for admin-only endpoints
- `express-validator` request validation
- Swagger docs with `swagger-jsdoc` and `swagger-ui-express`
- Consistent JSON responses in the format `{ success, message, data? }`

## Frontend Features

- React.js with Vite
- Register and login pages
- Protected dashboard route
- Axios API layer with automatic Bearer token injection
- Task list, create, edit, and delete flows
- Inline success and error feedback without `alert()`

## Setup

### 1. Clone or open the project

```bash
cd Primetrade.ai
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` using the values from `.env.example`:

```env
MONGO_URI=mongodb://127.0.0.1:27017/primetrade
JWT_SECRET=your_super_secret_jwt_key
PORT=5000
```

Run the backend:

```bash
npm run dev
```

The backend will start on `http://localhost:5000`.

### 3. Frontend setup

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside `frontend/` using the values from `.env.example`:

```env
VITE_API_BASE_URL=http://localhost:5000/api/v1
```

Run the frontend:

```bash
npm run dev
```

The frontend will start on `http://localhost:5173`.

## API Endpoints

### Auth

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`

### Tasks

- `GET /api/v1/tasks`
- `POST /api/v1/tasks`
- `GET /api/v1/tasks/:id`
- `PUT /api/v1/tasks/:id`
- `DELETE /api/v1/tasks/:id`

### Admin

- `GET /api/v1/admin/users`

## Swagger Testing

After the backend is running, open:

```text
http://localhost:5000/api/v1/docs
```

Use Swagger UI to:

1. Register a user with `POST /api/v1/auth/register`
2. Log in with `POST /api/v1/auth/login`
3. Copy the returned JWT token
4. Click `Authorize` in Swagger and paste the token as `Bearer <token>`
5. Test the protected task routes and admin route

## Validation Rules

- Register:
  - `name` is required
  - `email` must be valid
  - `password` must be at least 6 characters
- Task creation:
  - `title` is required

## Default Response Shape

Successful responses:

```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {}
}
```

Error responses:

```json
{
  "success": false,
  "message": "Validation failed"
}
```

## Scalability Note

This project can scale in a few straightforward ways:

- Run multiple backend instances behind a load balancer for horizontal scaling.
- Add Redis for caching and to support shared session or token-related coordination patterns.
- Split the system into focused services over time, such as a dedicated auth service and a task service.
- Move MongoDB to MongoDB Atlas for managed cloud hosting, backups, and replica set support.
- Add API gateway and observability layers as traffic grows so rate limiting, logging, and routing stay manageable.
