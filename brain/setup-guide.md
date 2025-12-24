# Setup Guide

## Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- npm or yarn

## Step-by-Step Setup

### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the backend folder:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/query_tracker
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
```

Seed the admin user:
```bash
npm run seed
```

Start the backend server:
```bash
npm start
# or for development with auto-reload
npm run dev
```

### 2. Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file in the frontend folder:
```
REACT_APP_API_URL=http://localhost:5000/api
```

Start the frontend development server:
```bash
npm start
```

The app will open at `http://localhost:3000`

### 3. Initial Login

Use these credentials to login:
- **Email**: admin@querytracker.com
- **Password**: admin123

**Important**: Change the password after first login!

### 4. Creating Additional Users

1. Login as admin
2. Navigate to Settings page
3. Click "Add User" button
4. Fill in user details and assign role
5. User can now login with their credentials

## Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running
- Check MONGODB_URI in .env file
- For cloud MongoDB, use connection string format: `mongodb+srv://user:pass@cluster.mongodb.net/dbname`

### Port Already in Use
- Change PORT in backend/.env
- Update REACT_APP_API_URL in frontend/.env accordingly

### CORS Issues
- Ensure backend CORS is configured correctly
- Check that frontend URL matches allowed origins

### Authentication Issues
- Clear browser localStorage
- Check JWT_SECRET is set in backend/.env
- Verify token expiration settings

## Production Deployment

### Backend
1. Set NODE_ENV=production
2. Use strong JWT_SECRET
3. Configure MongoDB connection string
4. Use process manager (PM2) for Node.js
5. Set up reverse proxy (nginx)

### Frontend
1. Build production bundle: `npm run build`
2. Serve static files from build folder
3. Configure API URL for production
4. Set up HTTPS

## Environment Variables Summary

### Backend (.env)
- `PORT`: Server port (default: 5000)
- `MONGODB_URI`: MongoDB connection string
- `JWT_SECRET`: Secret key for JWT tokens

### Frontend (.env)
- `REACT_APP_API_URL`: Backend API URL

