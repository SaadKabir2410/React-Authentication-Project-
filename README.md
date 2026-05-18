#  Full Stack Events & Authentication System

A modern full-stack application built using **React.js** (Frontend) and **Node.js + Express.js** (Backend).
This project provides an events management dashboard with user authentication, including registration, login, JWT-based authorization, and protected routes. Data is managed via a lightweight local JSON storage, making it incredibly easy to set up and run without database configuration.

---

#  Overview

This project demonstrates how to build a React application with React Router v6 (using loaders, actions, and Data API) and securely communicate with a REST API backend.

The application features:
- Frontend client built with React 19 & React Router v6
- RESTful backend API built with Express.js
- JWT Authentication & Route Protection
- Password Hashing with bcryptjs
- Local JSON file-based database for zero-config setup
- Modern UI with pure CSS and CSS Modules

---

#  Features

##  Frontend Features
- Modern React UI with Component-based Architecture
- React Router v6 implementation (Loaders & Actions)
- User Registration & Login Forms
- Public Events Dashboard
- Protected Event Management (Create, Edit, Delete)
- Authentication State Management
- Error Handling & Validation
- Responsive CSS-module Styling

##  Backend Features
- REST API Architecture
- JWT Token Authentication (`jsonwebtoken`)
- Password Encryption (`bcryptjs`)
- Middleware-based Authorization
- Local JSON Database (Zero-config)
- Input Validation
- Error Handling Middleware

---

#  Technology Stack

## Frontend
| Technology | Purpose |
|------------|----------|
| React.js | Frontend Library (v19) |
| React Router | Routing (v6+ Data API) |
| Fetch API | API Communication |
| CSS Modules | Scoped Styling |

## Backend
| Technology | Purpose |
|------------|----------|
| Node.js | Runtime Environment |
| Express.js | Backend Framework |
| JWT | Authentication |
| bcryptjs | Password Hashing |
| UUID | Unique Identifier Generation |

---

#  Project Structure

```bash
Authentication-Project/
│
├── frontend/                 # React Application
│   ├── public/
│   ├── src/
│   │   ├── components/       # Reusable UI components (e.g., AuthForm, EventForm)
│   │   ├── pages/            # Route components (Home, Events, Authentication)
│   │   ├── App.js            # React Router Configuration
│   │   ├── index.js          # React Entry Point
│   │   └── index.css         # Global Styles
│   └── package.json
│
└── backend/                  # Express API Server
    ├── data/                 # JSON Database files (events.json, user.json)
    ├── routes/               # API Routes (auth.js, events.js)
    ├── util/                 # Utilities (auth, validation, errors)
    ├── app.js                # Express App Entry Point
    └── package.json
```

---

#  Installation Guide

##  Backend Setup

Open a terminal and navigate to the backend folder:
```bash
cd backend
```

Install the dependencies:
```bash
npm install
```

Start the backend server:
```bash
npm start
```
*The backend server will run at: `http://localhost:8080`*

---

##  Frontend Setup

Open a new terminal and navigate to the frontend folder:
```bash
cd frontend
```

Install the dependencies:
```bash
npm install
```

Start the frontend development server:
```bash
npm start
```
*The frontend application will run at: `http://localhost:3000`*

---

#  Authentication Workflow

## Registration Flow
1. User submits registration details via the Frontend `AuthForm`.
2. Backend validates user input.
3. Password gets hashed using `bcryptjs`.
4. User data stored locally in `backend/data/events.json` / `users`.
5. JWT token is generated and returned to the frontend.

## Login Flow
1. User submits login credentials.
2. Backend verifies email and hashed password.
3. JWT token generated and sent to frontend.
4. Frontend stores token securely for subsequent requests.

---

#  Authorization Process

Protected routes on the backend (e.g., Creating, Editing, or Deleting Events) require:
- A valid JWT Token sent from the frontend.
- `Authorization` Header.
- Middleware Verification (`checkAuth` in backend).

**Example Header:**
```http
Authorization: Bearer <your_jwt_token>
```

---

#  API Endpoints

## Authentication Routes (`/`)
| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/signup` | Register new user |
| POST | `/login` | Login existing user |

## Event Routes (`/events`)
| Method | Endpoint | Description | Auth Required |
|--------|-----------|-------------|---------------|
| GET | `/events` | Get all events | No |
| GET | `/events/:id` | Get specific event | No |
| POST | `/events` | Create new event | **Yes** |
| PATCH | `/events/:id` | Edit event | **Yes** |
| DELETE | `/events/:id` | Delete event | **Yes** |

---

#  Security Practices

- **Password Hashing**: Passwords are never saved in plain text.
- **JWT Authentication**: Secure and stateless user sessions.
- **Protected API Routes**: Only authorized users can mutate event data.
- **Input Validation**: Backend guards against invalid data.
- **Cross-Origin Resource Sharing (CORS)**: Configured in the backend to communicate safely with the frontend.

---

#  Future Improvements

- Add robust Token Expiration handling on the frontend.
- Implement user Logout functionality (Clearing the token).
- Protect Frontend Routes using React Router `loaders`.
- Transition from Local JSON files to a full-fledged database like MongoDB.

---

#  License

This project is licensed under the MIT License.
