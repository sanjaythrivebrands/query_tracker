# Architecture Documentation

## Project Structure

```
Query_tracker/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Layout.js
│   │   │   ├── ProtectedRoute.js
│   │   │   ├── QueryModal.js
│   │   │   └── UserModal.js
│   │   ├── context/
│   │   │   └── AuthContext.js
│   │   ├── pages/
│   │   │   ├── Login.js
│   │   │   ├── Dashboard.js
│   │   │   ├── QueriesList.js
│   │   │   ├── Reports.js
│   │   │   └── Settings.js
│   │   ├── utils/
│   │   │   └── api.js
│   │   ├── App.js
│   │   └── index.css
│   └── package.json
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   └── Query.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── queries.js
│   │   ├── users.js
│   │   └── reports.js
│   ├── middleware/
│   │   └── auth.js
│   ├── scripts/
│   │   └── seed.js
│   ├── server.js
│   └── package.json
└── brain/
    └── (documentation files)
```

## Frontend Architecture

### Component Structure
- **Layout**: Main layout with sidebar navigation
- **ProtectedRoute**: Route guard for authentication and authorization
- **QueryModal**: Modal for creating/editing queries
- **UserModal**: Modal for creating/editing users

### Context
- **AuthContext**: Global authentication state management

### Pages
- **Login**: Authentication page
- **Dashboard**: Analytics and KPIs
- **QueriesList**: Query management with filters
- **Reports**: Report generation and download
- **Settings**: User management (admin only)

## Backend Architecture

### Models
- **User**: User schema with authentication
- **Query**: Query schema with relationships

### Routes
- **auth.js**: Authentication endpoints
- **queries.js**: Query CRUD operations
- **users.js**: User management (admin only)
- **reports.js**: Report generation endpoints

### Middleware
- **auth.js**: JWT authentication and admin authorization

## Data Flow

1. User logs in → JWT token stored in localStorage
2. Token sent with each API request via axios interceptor
3. Backend validates token and extracts user info
4. Role-based access control enforced at route level
5. Data filtered based on user role and permissions

## Security Features

- Password hashing with bcrypt
- JWT token-based authentication
- Role-based access control
- Input validation with express-validator
- CORS configuration
- Token expiration handling

