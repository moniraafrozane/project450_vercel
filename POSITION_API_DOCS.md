# Position Assignment API Documentation

## Overview

The Position Assignment system in Admin Command Center allows admins to assign executive roles to members.

## Frontend

- **Button**: "Assign Executive Role" in Admin Command Center
- **Dialog**: Opens when button is clicked
- **Form Fields**: Name, Student ID (optional), Email (optional), Position selection
- **Location**: [src/app/admin/page.tsx](src/app/admin/page.tsx)

## Backend API Endpoints

### 1. Assign Position (Role-Based Payload)

**Endpoint**: `POST /api/positions/assign`

**Available Roles**:

- `VICE_PRESIDENT` → Vice President
- `GENERAL_SECRETARY` → General Secretary
- `EVENT_CULTURAL_SECRETARY` → Event and Cultural Secretary
- `SPORTS_SECRETARY` → Sport Secretary
- `PUBLICATION_SECRETARY` → Publication Secretary
- `ASSISTANT_EVENT_CULTURAL_SECRETARY` → Assistant Event and Cultural Secretary
- `EXECUTIVE_MEMBER` → Executive Member

**Request Payload**:

```json
{
  "name": "Rahim Uddin",
  "studentId": "2020-1-60-001",
  "email": "rahim@gmail.com",
  "role": "VICE_PRESIDENT"
}
```

**Success Response** (201):

```json
{
  "success": true,
  "message": "Position assigned successfully",
  "data": {
    "name": "Rahim Uddin",
    "studentId": "2020-1-60-001",
    "email": "rahim@gmail.com",
    "role": "VICE_PRESIDENT",
    "assignedAt": "2026-03-03T10:30:00Z"
  }
}
```

**Error Response** (400/404/500):

```json
{
  "success": false,
  "message": "User not found for provided email/studentId"
}
```

### 2. Get All Positions

**Endpoint**: `GET /api/positions`

**Response**:

```json
{
  "success": true,
  "count": 7,
  "positions": [
    {
      "id": "pos-123",
      "title": "Vice President",
      "user": {
        "id": "user-456",
        "name": "Rahim Uddin",
        "email": "rahim@gmail.com",
        "studentId": "2020-1-60-001"
      }
    }
  ]
}
```

### 3. Get Available Positions (Unassigned)

**Endpoint**: `GET /api/positions/available`

**Response**:

```json
{
  "success": true,
  "count": 6,
  "positions": [
    {
      "id": "pos-124",
      "title": "General Secretary"
    }
  ]
}
```

### 4. Get User's Positions

**Endpoint**: `GET /api/positions/user/:userId`

### 5. Assign Position by Title

**Endpoint**: `POST /api/positions/assign-by-title`

**Request**:

```json
{
  "positionTitle": "Vice President",
  "userId": "user-123"
}
```

### 6. Unassign Position

**Endpoint**: `PUT /api/positions/:id/unassign`

### 7. Initialize Positions

**Endpoint**: `POST /api/positions/init`
**Note**: Called automatically if positions don't exist

## Authentication

All endpoints require JWT token in Authorization header:

```
Authorization: Bearer <token>
```

## Database Schema

```prisma
model Position {
  id          String    @id @default(uuid())
  title       String    @unique
  description String?
  userId      String?
  user        User?     @relation(fields: [userId], references: [id], onDelete: SetNull)
  isActive    Boolean   @default(true)
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
}
```

## File Locations

### Frontend

- Dialog Component: [src/app/admin/page.tsx](src/app/admin/page.tsx)
- API Helper: [src/lib/api.ts](src/lib/api.ts) → `positionAPI.assignPositionByRolePayload()`

### Backend

- Controller: [controllers/positionController.js](controllers/positionController.js)
- Routes: [routes/positions.js](routes/positions.js)
- Server: [server.js](server.js) - Route registered at `/api/positions`

## Testing the API

### Using cURL

```bash
curl -X POST http://localhost:5000/api/positions/assign \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "name": "Rahim Uddin",
    "studentId": "2020-1-60-001",
    "email": "rahim@gmail.com",
    "role": "VICE_PRESIDENT"
  }'
```

### Using Postman

1. Set method to `POST`
2. URL: `http://localhost:5000/api/positions/assign`
3. Headers:
   - `Content-Type: application/json`
   - `Authorization: Bearer <JWT_TOKEN>`
4. Body (raw JSON):

```json
{
  "name": "Rahim Uddin",
  "studentId": "2020-1-60-001",
  "email": "rahim@gmail.com",
  "role": "VICE_PRESIDENT"
}
```

## How It Works

1. **Admin clicks "Assign Executive Role"** button in Admin Command Center
2. **Dialog opens** showing available positions:
   - Vice President
   - General Secretary
   - Event and Cultural Secretary
   - Sport Secretary
   - Publication Secretary
   - Assistant Event and Cultural Secretary
   - Executive Member
3. **Admin selects a position** and enters:
   - Member Name (required)
   - Student ID (optional)
   - Email (optional)
4. **Frontend sends request** to `POST /api/positions/assign` with role enum
5. **Backend validates**:
   - User exists by email or studentId
   - Name matches user record
   - Position is not already assigned (except Executive Member)
6. **Position is assigned** to the user
7. **Success message** shows confirmation

## Features

✅ Auto-initializes positions if not found
✅ Supports role-based payload matching your MongoDB sample
✅ Validates user existence before assignment
✅ Prevents duplicate role assignment (except Executive Member - multiple allowed)
✅ JWT-protected endpoints
✅ Returns assigned position details on success
✅ Comprehensive error messages

## Next Steps

1. Start backend: `npm start` (from projectbackend directory)
2. Start frontend: `npm run dev` (from projectfront directory)
3. Login as admin user
4. Navigate to Admin Command Center
5. Click "Assign Executive Role"
6. Select a position and fill in member details
7. Click "Assign Position" to submit
