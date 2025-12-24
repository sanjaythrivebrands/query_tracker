# API Endpoints Documentation

## Base URL
`http://localhost:5000/api`

## Authentication Endpoints

### POST /auth/register
Register a new user (Admin only)

**Headers:**
```
Authorization: Bearer <token>
```

**Body:**
```json
{
  "name": "User Name",
  "email": "user@example.com",
  "password": "password123",
  "role": "user" // or "admin"
}
```

**Response:**
```json
{
  "message": "User created successfully",
  "user": {
    "id": "...",
    "name": "User Name",
    "email": "user@example.com",
    "role": "user"
  }
}
```

### POST /auth/login
Login user

**Body:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "token": "jwt_token_here",
  "user": {
    "id": "...",
    "name": "User Name",
    "email": "user@example.com",
    "role": "user"
  }
}
```

### GET /auth/me
Get current user info

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "user": {
    "id": "...",
    "name": "User Name",
    "email": "user@example.com",
    "role": "user"
  }
}
```

## Query Endpoints

### GET /queries
Get all queries with filters

**Query Parameters:**
- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 10)
- `status` (optional): Filter by status (Open, In-Progress, Closed)
- `assignedTo` (optional): Filter by assigned user ID
- `createdBy` (optional): Filter by creator user ID
- `search` (optional): Global search (customer name, mobile, query type)

**Response:**
```json
{
  "queries": [...],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "pages": 10
  }
}
```

### GET /queries/:id
Get single query

### POST /queries
Create new query

**Body:**
```json
{
  "platform": "Website",
  "customerName": "John Doe",
  "customerMobile": "1234567890",
  "customerEmail": "john@example.com",
  "companyName": "Company Inc",
  "location": "City, Country",
  "customerQuery": "Query text here",
  "agentRemark": "Agent notes",
  "queryReceivedDate": "2024-01-01",
  "agentCallingDate": "2024-01-02",
  "status": "Open",
  "assignedTo": "user_id_here",
  "queryType": "Support"
}
```

### PUT /queries/:id
Update query

### DELETE /queries/:id
Delete query (Admin only)

## User Endpoints (Admin Only)

### GET /users
Get all users

### GET /users/:id
Get single user

### PUT /users/:id
Update user

**Body:**
```json
{
  "name": "Updated Name",
  "email": "updated@example.com",
  "role": "admin",
  "isActive": true
}
```

### DELETE /users/:id
Deactivate user (soft delete)

## Report Endpoints

### GET /reports/:type
Get report data

**Types:** `all`, `my`, `open`, `closed`, `in-progress`

### GET /reports/:type/excel
Download Excel report

### GET /reports/:type/pdf
Download PDF report

### GET /reports/:type/csv
Download CSV report

## Error Responses

All endpoints return errors in this format:

```json
{
  "message": "Error message here"
}
```

Status codes:
- 200: Success
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 500: Server Error

