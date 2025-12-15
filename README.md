# Payments App

A full-stack peer-to-peer payments app built with the MERN stack. It includes user authentication, account balance management, user search, and atomic money transfers using MongoDB sessions.

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, React Router, Axios
- **Backend:** Node.js, Express.js, MongoDB, Mongoose
- **Authentication & Validation:** JWT, Zod
- **Database Setup:** MongoDB replica set using Docker

## Features

- User signup and signin with JWT-based authentication
- Protected routes for account and profile operations
- Automatic account creation with initial balance
- Dashboard to view user details and current balance
- Search users by name
- Send money to another user
- Atomic transfer logic using MongoDB sessions to prevent partial balance updates
- REST APIs for user, account, and transaction operations

## Project Structure

```text
payments-app-main/
|-- backend/
|   |-- routes/
|   |-- db.js
|   |-- index.js
|   |-- middlewares.js
|   `-- types.js
|-- frontend/
|   `-- src/
|       |-- components/
|       |-- pages/
|       `-- App.jsx
|-- Dockerfile
`-- README.md
```

## API Routes

### User

| Method | Route | Description |
| --- | --- | --- |
| `POST` | `/api/v1/user/signup` | Create a new user |
| `POST` | `/api/v1/user/signin` | Login and receive JWT |
| `GET` | `/api/v1/user/me` | Get logged-in user details |
| `GET` | `/api/v1/user/bulk?filter=` | Search users |
| `PUT` | `/api/v1/user/update` | Update user details |

### Account

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/api/v1/accounts/balance` | Get account balance |
| `POST` | `/api/v1/accounts/transfer` | Transfer money to another user |

## Local Setup

### 1. Start MongoDB

MongoDB transactions need a replica set. The included Dockerfile starts MongoDB with replica set support.

```bash
docker build -t payments-mongo .
docker run -p 27017:27017 --name payments-mongo payments-mongo
```

### 2. Configure backend

Create `backend/.env`:

```env
MONGO_URI=mongodb://localhost:27017/payments-app?replicaSet=rs
JWT_SECRET=your_jwt_secret
```

### 3. Run backend

```bash
cd backend
npm install
node index.js
```

Backend runs on `http://localhost:3000`.

### 4. Run frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173`.

