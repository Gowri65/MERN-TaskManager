# MERN Task Manager

A simple task management application built using the MERN stack (MongoDB, Express.js, React, and Node.js). It allows users to create, view, update, complete, and delete tasks.

## Features

- Create new tasks.
- View the list of tasks.
- Mark tasks as completed.
- Delete tasks.
- React-based user interface.
- REST API built with Node.js and Express.js.
- MongoDB integration for task storage.

*Note: Verify each feature in the running application before presenting it as working.*

## Tech Stack

**Frontend**
- React
- Vite
- Tailwind CSS

**Backend**
- Node.js
- Express.js
- MongoDB

## Project Structure

```text
TaskManager/
├── backend/
│   ├── server.js
│   ├── package.json
│   └── ...
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database (local or MongoDB Atlas)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Gowri65/TaskManager.git
cd TaskManager
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
MONGO_URI=your_mongodb_connection_string
```

Replace the placeholder with your actual MongoDB connection string.

Start the backend:

```bash
node server.js
```

### 3. Set up the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## API Overview

The backend provides REST API operations for task management:

| Operation | HTTP Method | Purpose |
|---|---|---|
| Create task | POST | Add a new task |
| Get tasks | GET | Retrieve tasks |
| Update task | PUT/PATCH | Update task details or completion status |
| Delete task | DELETE | Remove a task |

Refer to the backend route files for the exact endpoint paths and request formats.

## Environment Variables

| Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB connection string |

Do not commit your `.env` file or expose database credentials.

## Code0 Usage

The Code0 VS Code extension was used during project review for:

1. Understanding the application architecture and data flow.
2. Reviewing backend API validation and error handling.
3. Inspecting frontend API integration and form handling.
4. Reviewing backend CRUD operations.

The findings and any changes should be documented only after reviewing Code0's actual output and independently checking the relevant code.

## Screenshots

Add screenshots of the actual running application here.

```text
screenshots/
├── task-list.png
└── task-completion.png
```

## Future Improvements

- Improve input validation.
- Add clearer loading and error states.
- Add automated backend and frontend tests.
- Improve responsive UI and accessibility.

