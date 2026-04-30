# Event Marketplace Registration - Complete Setup Guide

## Overview

The Event Marketplace registration system is now fully implemented with backend API and frontend integration.

## Backend Implementation

### Database Schema (Already Migrated)

The Prisma schema includes:

- **Event Model**: Stores event details (title, description, venue, dates, fees, etc.)
- **EventRegistration Model**: Tracks user registrations for events
- **Relations**: Events have many registrations, each registration links to a user and event

### API Endpoints

#### Base URL: `http://localhost:5000/api/events`

#### 1. Get All Events (Public)

```
GET /api/events
```

**Query Parameters:**

- `status` - Filter by status (upcoming/ongoing/completed/cancelled)
- `category` - Filter by category
- `search` - Search in title/description
- `upcoming` - true/false (shows only future events)
- `page` - Page number (default: 1)
- `limit` - Items per page (default: 10)

**Response:**

```json
{
  "success": true,
  "events": [
    {
      "id": "uuid",
      "title": "Tech Conference 2026",
      "description": "Annual technology conference",
      "category": "Technology",
      "venue": "Main Auditorium",
      "eventDate": "2026-03-15T00:00:00.000Z",
      "startTime": "09:00",
      "endTime": "17:00",
      "maxParticipants": 100,
      "registrationDeadline": "2026-03-10T00:00:00.000Z",
      "registrationFee": 500,
      "organizerName": "CSE Society",
      "status": "upcoming",
      "_count": {
        "registrations": 45
      }
    }
  ],
  "pagination": {
    "total": 50,
    "page": 1,
    "limit": 10,
    "pages": 5
  }
}
```

#### 2. Register for Event (Protected)

```
POST /api/events/:eventId/register
Authorization: Bearer <token>
```

**Request Body:**

```json
{
  "remarks": "Looking forward to this event" // optional
}
```

**Response:**

```json
{
  "success": true,
  "message": "Successfully registered for the event",
  "registration": {
    "id": "uuid",
    "userId": "uuid",
    "userName": "John Doe",
    "userEmail": "john@example.com",
    "userPhone": "+1234567890",
    "eventId": "uuid",
    "registrationDate": "2026-01-30T10:00:00.000Z",
    "status": "confirmed",
    "paymentStatus": "pending",
    "remarks": "Looking forward to this event"
  }
}
```

**Error Responses:**

- `400` - Event not found / Registration deadline passed / Event full / Already registered
- `401` - Unauthorized (not logged in)
- `500` - Server error

#### 3. Cancel Registration (Protected)

```
DELETE /api/events/:eventId/register
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "message": "Registration cancelled successfully"
}
```

#### 4. Get My Registrations (Protected)

```
GET /api/events/my/registrations
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "registrations": [
    {
      "id": "uuid",
      "userId": "uuid",
      "userName": "John Doe",
      "userEmail": "john@example.com",
      "eventId": "uuid",
      "registrationDate": "2026-01-30T10:00:00.000Z",
      "status": "confirmed",
      "paymentStatus": "pending",
      "event": {
        // Full event details
      }
    }
  ]
}
```

## Frontend Implementation

### Updated Files

#### 1. `/projectfront/src/lib/api.ts`

Added complete event API functions:

- `eventAPI.getAllEvents()` - Fetch all events with filters
- `eventAPI.getEventById()` - Get single event details
- `eventAPI.registerForEvent()` - Register for an event
- `eventAPI.cancelRegistration()` - Cancel event registration
- `eventAPI.getMyRegistrations()` - Get user's registrations
- Plus more for event management (create, update, delete)

#### 2. `/projectfront/src/app/student/events/page.tsx`

Complete event marketplace page with:

- Real-time event fetching from backend
- Category filtering
- Search functionality
- Event status indicators (Open, Closing Soon, Full, etc.)
- One-click registration with "Register" button
- Automatic status updates after registration
- Error handling and loading states

#### 3. `/projectfront/src/app/student/applications/page.tsx`

Updated to show user's event registrations:

- List of all registered events
- Registration status (confirmed/waitlisted/cancelled)
- Payment status (pending/paid/refunded)
- Event details (date, time, venue, fee)
- Cancel registration functionality
- Payment button for unpaid registrations

## How It Works

### Registration Flow

1. **User browses events** at `/student/events`
   - Events are fetched from `GET /api/events?upcoming=true`
   - Only published, upcoming events are shown
   - Registration count and spots left are displayed

2. **User clicks "Register" button**
   - Frontend calls `POST /api/events/:eventId/register`
   - Backend validates:
     - User is authenticated
     - Event exists and is published
     - Registration deadline hasn't passed
     - Event isn't full
     - User hasn't already registered
   - Creates EventRegistration record with user details

3. **Registration successful**
   - Success message shown to user
   - Event list refreshes to show updated registration count
   - User can view their registration in `/student/applications`

4. **View registrations**
   - Navigate to `/student/applications`
   - Shows all user's registrations with event details
   - Displays registration status and payment status
   - Option to cancel registration (updates status to 'cancelled')

## Testing the Implementation

### 1. Start Backend Server

```bash
cd projectbackend
npm install
npm start
```

Server runs on `http://localhost:5000`

### 2. Start Frontend Server

```bash
cd projectfront
npm install
npm run dev
```

Frontend runs on `http://localhost:3000`

### 3. Create Test Events

**Option A: Using the API directly**

```bash
# First login to get token
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"your@email.com","password":"yourpassword"}'

# Create event
curl -X POST http://localhost:5000/api/events \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "title": "Tech Workshop",
    "description": "Learn modern web development",
    "category": "Tech",
    "venue": "Room 101",
    "eventDate": "2026-03-15",
    "startTime": "10:00",
    "endTime": "15:00",
    "maxParticipants": 50,
    "registrationDeadline": "2026-03-10",
    "registrationFee": 0,
    "organizerName": "CSE Society"
  }'
```

**Option B: Use the frontend** (if society/admin role)

- Login as society/admin user
- Navigate to event creation page
- Fill in event details and submit

### 4. Test Registration Flow

1. **Login as student**
   - Go to `http://localhost:3000/login?role=student`
   - Login with student credentials

2. **Browse events**
   - Navigate to `/student/events`
   - Should see list of upcoming events
   - Try filtering by category
   - Try searching for events

3. **Register for event**
   - Click "Register" button on any event
   - Should see success message
   - Registration count should increase

4. **View registrations**
   - Navigate to `/student/applications`
   - Should see your registered events
   - Check registration status and payment status

5. **Cancel registration**
   - Click "Cancel Registration" button
   - Confirm cancellation
   - Status should update to "cancelled"

## Key Features

### Smart Status Detection

- **Open**: Registration is available
- **Closing Soon**: Less than 3 days until deadline
- **Full**: Maximum participants reached
- **Registration Closed**: Past deadline
- **Completed**: Event has ended
- **Cancelled**: Event was cancelled

### Automatic Validations

- Can't register twice for same event
- Can't register if event is full
- Can't register after deadline
- Payment status automatically set based on fee (free events = paid, paid events = pending)

### User Experience

- Loading states during API calls
- Error messages for failed operations
- Success confirmations
- Real-time data updates
- Responsive design for mobile/desktop

## Environment Variables

Ensure these are set in your `.env` files:

**Backend (.env):**

```env
DATABASE_URL=postgresql://...
DIRECT_URL=postgresql://...
PORT=5000
JWT_SECRET=your-secret-key
FRONTEND_URL=http://localhost:3000
```

**Frontend (.env.local):**

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

## Security Features

1. **Authentication Required**: Registration endpoints require valid JWT token
2. **Authorization**: Users can only cancel their own registrations
3. **Rate Limiting**: Prevents abuse of registration endpoints
4. **CORS Protection**: Only frontend URL can access API
5. **Input Validation**: All inputs validated before processing

## Future Enhancements

Potential additions:

- Payment gateway integration
- QR code generation for tickets
- Email notifications for registration confirmation
- Event reminders
- Waiting list when event is full
- Bulk registration for teams
- Event certificates upon completion
- Rating and review system

## Troubleshooting

### Common Issues

1. **"Failed to load events"**
   - Check backend server is running
   - Verify NEXT_PUBLIC_API_URL is correct
   - Check browser console for CORS errors

2. **"Unauthorized" error**
   - User not logged in
   - Token expired - logout and login again
   - Check Authorization header is being sent

3. **"Already registered"**
   - User has already registered for this event
   - Check `/student/applications` for existing registration

4. **"Event is full"**
   - Maximum participants limit reached
   - Consider implementing waiting list feature

5. **Database connection errors**
   - Check DATABASE_URL is correct
   - Ensure PostgreSQL is running
   - Run `npx prisma generate` to update client

## API Testing with Postman/Thunder Client

Import these example requests:

**Get Events:**

```
GET http://localhost:5000/api/events?upcoming=true
```

**Register for Event:**

```
POST http://localhost:5000/api/events/:eventId/register
Headers:
  Authorization: Bearer YOUR_TOKEN
Body:
{
  "remarks": "Excited to join!"
}
```

**Get My Registrations:**

```
GET http://localhost:5000/api/events/my/registrations
Headers:
  Authorization: Bearer YOUR_TOKEN
```

## Summary

The Event Marketplace registration system is now fully functional with:

- ✅ Complete backend API with Prisma ORM
- ✅ Frontend integration with React/Next.js
- ✅ User authentication and authorization
- ✅ Real-time event browsing and filtering
- ✅ One-click event registration
- ✅ Registration management (view & cancel)
- ✅ Payment status tracking
- ✅ Error handling and validation
- ✅ Responsive UI design

Users can now browse events, register with a single click, view their registrations, and manage their event participation seamlessly.
