# Query Tracker Portal - Project Overview

## Project Description
A comprehensive query tracking system with role-based access control (Admin and User roles) built with React and Node.js, featuring a glassmorphic UI design.

## Tech Stack

### Frontend
- React 18
- Tailwind CSS
- React Router DOM
- Axios
- Recharts (for charts)

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Bcrypt for password hashing

## Features

### 1. Dashboard
- KPI cards showing total, open, in-progress, and closed queries
- Pie chart for query sources (Website, Email, Phone, WhatsApp)
- Bar charts for monthly queries and queries by user (admin only)
- Recent queries table

### 2. Queries List
- Tabs: All Queries, My Queries
- Filters: Global search, status filter, user filter (admin only)
- CRUD operations with role-based permissions
- Query assignment (admin only)

### 3. Reports
- Multiple report types: All, My, Open, Closed, In-Progress
- Export formats: Excel, PDF, CSV
- Role-based data filtering

### 4. Settings (Admin Only)
- User management
- Create, update, and deactivate users
- Role assignment

## Design System
- Glassmorphic UI with dark blue (#0a1929) and golden (#d4af37) gradient
- Transparent backgrounds with backdrop blur
- Soft glow effects
- Modern, futuristic aesthetic

## Authentication
- JWT-based authentication
- Role-based access control (RBAC)
- Protected routes
- Token expiration handling

## Database Models

### User Model
- name, email, password, role, isActive
- Password hashing with bcrypt
- Timestamps

### Query Model
- platform, customerName, customerMobile, customerEmail
- companyName, location, customerQuery, agentRemark
- queryReceivedDate, agentCallingDate, status
- assignedTo, createdBy, queryType
- Timestamps

## API Endpoints

### Auth
- POST /api/auth/register - Register user (admin only)
- POST /api/auth/login - Login
- GET /api/auth/me - Get current user

### Queries
- GET /api/queries - Get all queries with filters
- GET /api/queries/:id - Get single query
- POST /api/queries - Create query
- PUT /api/queries/:id - Update query
- DELETE /api/queries/:id - Delete query (admin only)

### Users
- GET /api/users - Get all users (admin only)
- GET /api/users/:id - Get single user (admin only)
- PUT /api/users/:id - Update user (admin only)
- DELETE /api/users/:id - Deactivate user (admin only)

### Reports
- GET /api/reports/:type - Get report data
- GET /api/reports/:type/excel - Download Excel
- GET /api/reports/:type/pdf - Download PDF
- GET /api/reports/:type/csv - Download CSV

## Getting Started

### Backend Setup
1. Navigate to backend folder
2. Install dependencies: `npm install`
3. Create .env file with MONGODB_URI, JWT_SECRET, PORT
4. Seed admin user: `npm run seed`
5. Start server: `npm start` or `npm run dev`

### Frontend Setup
1. Navigate to frontend folder
2. Install dependencies: `npm install`
3. Create .env file with REACT_APP_API_URL
4. Start development server: `npm start`

## Default Admin Credentials
- Email: admin@querytracker.com
- Password: admin123
- **Important**: Change password after first login!

