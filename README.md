# Query Tracker Portal

A comprehensive query tracking system with role-based access control (Admin and User roles).

## Features

- **Dashboard**: KPI cards, charts, query analytics, and recent queries
- **Queries List**: Manage queries with filters, tabs, and CRUD operations
- **Reports**: Export queries in Excel, PDF, or CSV formats
- **Settings**: User management (Admin only)

## Tech Stack

- **Frontend**: React, Tailwind CSS, React Router
- **Backend**: Node.js, Express, MongoDB
- **Design**: Glassmorphic UI with dark blue and golden gradient

## Project Structure

```
Query_tracker/
├── frontend/          # React application
├── backend/           # Node.js API server
└── brain/            # Project documentation and knowledge base
```

## Getting Started

### Backend Setup

```bash
cd backend
npm install
npm start
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

## Environment Variables

### Backend (.env)
- `PORT`: Server port (default: 5000)
- `MONGODB_URI`: MongoDB connection string
- `JWT_SECRET`: Secret key for JWT tokens

### Frontend (.env)
- `REACT_APP_API_URL`: Backend API URL

