# AI Job Tracker

A full-stack job application tracking platform built using **Python, FastAPI, PostgreSQL, React, and Vite**.

AI Job Tracker helps users manage their job applications, track application statuses, and organize their job search in one place.

## Features

- User registration and authentication
- JWT-based authentication
- Password hashing and verification
- Create, read, update, and delete job applications
- Search and filter job applications
- Sort and paginate applications
- PostgreSQL database integration
- Input validation using Pydantic
- Automated API testing using Pytest
- React-based frontend dashboard

## Technology Stack

### Backend
- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Pydantic
- JWT Authentication
- Pytest

### Frontend
- React 19
- Vite
- JavaScript
- CSS

### Tools
- Git and GitHub
- VS Code

## Project Structure

```text
AIJobTracker/
│
├── app/
│   ├── core/
│   ├── models/
│   ├── routers/
│   ├── schemas/
│   ├── services/
│   ├── database.py
│   └── main.py
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── tests/
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## Backend Setup

### 1. Clone the repository

```bash
git clone https://github.com/hitesh-singh12453/AI-Job-Tracker.git
cd AI-Job-Tracker
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=your_postgresql_database_url
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Replace the placeholder values with your actual PostgreSQL connection URL and a secure secret key.

### 6. Run the backend

```bash
uvicorn app.main:app --reload
```

Backend runs at:

`http://127.0.0.1:8000`

## Frontend Setup

### 1. Navigate to the frontend directory

```bash
cd frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the backend URL

Create a `.env.local` file inside the `frontend` directory:

```env
VITE_API_URL=http://127.0.0.1:8000
```

### 4. Start the frontend

```bash
npm run dev
```

Frontend runs at:

`http://localhost:5173`

### 5. Create a production build

```bash
npm run build
```

The production build is generated inside the `frontend/dist` directory.

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Authenticate and generate JWT token |
| GET | `/auth/me` | Get current authenticated user |

### Job Applications

| Method | Endpoint | Description |
|---|---|---|
| POST | `/applications/` | Create a job application |
| GET | `/applications/` | Get user's applications |
| GET | `/applications/{application_id}` | Get a specific application |
| PUT | `/applications/{application_id}` | Update an application |
| DELETE | `/applications/{application_id}` | Delete an application |

### General

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Home endpoint |
| GET | `/test-db` | Test database connectivity |

## Interactive API Documentation

FastAPI provides interactive API documentation through Swagger UI.

After starting the backend, visit:

`http://127.0.0.1:8000/docs`

## Running Tests

Run all tests:

```bash
pytest
```

For detailed test output:

```bash
pytest -v
```

## Project Status

**In Development**

The core functionality includes user authentication, job application management, database integration, and a React-based frontend.

Future improvements may include additional job search features, analytics, and AI-powered functionality.