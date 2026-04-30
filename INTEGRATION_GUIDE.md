# Frontend-Backend Integration Guide

## Overview

The frontend (Next.js) has been successfully integrated with the backend (Express.js + PostgreSQL + Prisma). This document outlines the integration setup and usage.

## 🔧 Setup

### 1. Backend Setup

Navigate to the backend directory and install dependencies:

```bash
cd projectbackend
npm install
```

Create your `.env` file (copy from `.env.example`):

```bash
cp .env.example .env
```

Update the `.env` file with your PostgreSQL connection:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/projectdb?schema=public"
JWT_SECRET=your_jwt_secret_key_here_change_this_in_production
JWT_EXPIRE=7d
PORT=5000
FRONTEND_URL=http://localhost:3000
```

Generate Prisma client and run migrations:

```bash
npx prisma generate
npx prisma migrate dev --name init
```

Start the backend server:

```bash
npm run dev
```

The backend will run on `http://localhost:5000`

### 2. Frontend Setup

Navigate to the frontend directory and install dependencies:

```bash
cd projectfront
npm install
```

The `.env.local` file is already configured:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

Start the frontend development server:

```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## 📁 Key Files Created

### Backend Files

- **`prisma/schema.prisma`** - PostgreSQL database schema with User model
- **`config/prisma.js`** - Prisma client singleton
- **`utils/password.js`** - Password hashing utilities
- **Updated `server.js`** - Prisma connection and graceful shutdown
- **Updated `controllers/authController.js`** - Prisma queries instead of Mongoose
- **Updated `middleware/auth.js`** - Prisma user lookups

### Frontend Files

- **`src/lib/api.ts`** - Axios configuration with interceptors for auth tokens
- **`src/lib/auth.ts`** - Authentication service with login, register, logout functions
- **`src/components/auth/ProtectedRoute.tsx`** - Protected route wrapper component
- **`src/components/auth/UserProfile.tsx`** - User profile display component
- **Updated `src/app/login/page.tsx`** - Integrated login with backend API
- **Updated `src/app/register/page.tsx`** - Integrated registration with backend API
- **Updated `src/app/admin/login/page.tsx`** - Integrated admin login with backend API

## 🔐 Authentication Flow

### 1. User Registration

- User fills registration form at `/register`
- Frontend sends POST request to `/api/auth/register`
- Backend creates user in PostgreSQL with hashed password
- Backend returns JWT token and user data
- Frontend stores token in `localStorage` and redirects to role-specific dashboard

### 2. User Login

- User enters credentials at `/login?role=student` (or admin/society)
- Frontend sends POST request to `/api/auth/login` with email, password, and role
- Backend validates credentials and checks role match
- Backend returns JWT token and user data
- Frontend stores token and redirects to appropriate dashboard

### 3. Protected Routes

Wrap any protected page with the `ProtectedRoute` component:

```tsx
import ProtectedRoute from "@/components/auth/ProtectedRoute";

export default function StudentDashboard() {
  return (
    <ProtectedRoute allowedRoles={["student"]}>
      {/* Your page content */}
    </ProtectedRoute>
  );
}
```

### 4. Making Authenticated API Calls

The API client automatically includes the auth token:

```typescript
import api from "@/lib/api";

// Example: Get user profile
const response = await api.get("/auth/me");

// Example: Update profile
const response = await api.put("/auth/update", {
  name: "New Name",
  program: "Computer Science",
});
```

## 🛠️ Available API Endpoints

### Authentication

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user profile
- `PUT /api/auth/update` - Update user profile
- `PUT /api/auth/updatepassword` - Change password

### Request/Response Examples

**Register:**

```json
POST /api/auth/register
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "role": "student",
  "studentId": "2024001",
  "program": "Computer Science",
  "year": 2
}

Response:
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "student",
    ...
  }
}
```

**Login:**

```json
POST /api/auth/login
{
  "email": "john@example.com",
  "password": "password123",
  "role": "student"
}

Response: Same as register
```

## 🔒 Security Features

1. **JWT Authentication** - Secure token-based authentication
2. **Password Hashing** - bcrypt with cost factor 12
3. **CORS Protection** - Configured for frontend origin only
4. **Rate Limiting** - Protection against brute force attacks
5. **Helmet.js** - Security headers
6. **Token Expiry** - Automatic logout on token expiration

## 🚀 Usage Examples

### Display User Profile

```tsx
import UserProfile from "@/components/auth/UserProfile";

export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <UserProfile />
    </div>
  );
}
```

### Logout Functionality

```tsx
import { logout } from "@/lib/auth";
import { useRouter } from "next/navigation";

function LogoutButton() {
  const router = useRouter();

  const handleLogout = async () => {
    await logout();
    router.push("/login");
  };

  return <button onClick={handleLogout}>Logout</button>;
}
```

### Check User Role

```tsx
import { getStoredUser } from "@/lib/auth";

function AdminOnlyFeature() {
  const user = getStoredUser();

  if (user?.role !== "admin") {
    return null;
  }

  return <div>Admin feature</div>;
}
```

## 🐛 Troubleshooting

### CORS Errors

Ensure backend `FRONTEND_URL` in `.env` matches your frontend URL:

```env
FRONTEND_URL=http://localhost:3000
```

### 401 Unauthorized

- Check if token is stored in localStorage
- Verify token hasn't expired (default: 7 days)
- Ensure backend is running

### Database Connection Errors

- Verify PostgreSQL is running
- Check `DATABASE_URL` in backend `.env`
- Run `npx prisma migrate dev` if schema changed

## 📝 Next Steps

1. **Implement Protected Routes** - Wrap student, admin, and society pages with `ProtectedRoute`
2. **Add Role-Based UI** - Show/hide features based on user role
3. **Profile Management** - Create profile edit pages
4. **Password Reset** - Implement password reset flow
5. **Email Verification** - Add email verification feature

## 🤝 Contributing

When adding new API endpoints:

1. Update backend routes in `projectbackend/routes/`
2. Add controller methods in `projectbackend/controllers/`
3. Create service functions in `projectfront/src/lib/`
4. Update TypeScript types as needed

---

**Tech Stack:**

- Frontend: Next.js 16, React 19, TypeScript, Tailwind CSS
- Backend: Express.js, Prisma, PostgreSQL
- Authentication: JWT, bcrypt
- API Client: Axios
