# Event Registration Setup - Implementation Summary

## Overview

Event registration has been updated to capture comprehensive participant information required for all event registrations.

## Required Registration Fields

All event registrations now require the following fields:

1. **Full Name** - Auto-filled from user profile
2. **Registration Number** - Student/Participant ID (e.g., 20XX331XXX)
3. **Email Address** - Auto-filled from user profile
4. **Phone Number** - Auto-filled from user profile
5. **Team Name** - Name of the team/group registering
6. **Institution** - Name of the institution/organization
7. **Additional Remarks** - Optional notes (not required)

## Database Changes

### Schema Updates

- Updated `EventRegistration` model in `prisma/schema.prisma`
- Added three new fields:
  - `registrationNumber` (String, optional) - Student ID/Registration number
  - `teamName` (String, optional) - Team name if applicable
  - `institution` (String, optional) - Institution name

### Migration Applied

- Migration: `20260227095604_add_registration_detail_fields`
- Status: ✓ Successfully applied to PostgreSQL database
- Changes: Added three new nullable columns to `event_registrations` table

## Backend Changes

### Event Controller Update

- File: `projectbackend/controllers/eventController.js`
- Function: `registerForEvent`
- Updated to accept registration data:
  ```javascript
  {
    (registrationNumber, teamName, institution, remarks);
  }
  ```
- Auto-fills `registrationNumber` from user's `studentId` if not provided

## Frontend Changes

### New Registration Modal Component

- File: `projectfront/src/components/ui/event-registration-modal.tsx`
- Features:
  - Displays event title and registration form
  - Auto-filled fields (Full Name, Email, Phone)
  - Required input fields (Registration Number, Team Name, Institution)
  - Optional remarks field
  - Form validation before submission
  - Loading state management
  - Error handling with user-friendly messages

### Student Dashboard Update

- File: `projectfront/src/app/student/page.tsx`
- Changes:
  - Integrated EventRegistrationModal component
  - Added "Register Now" button that opens the registration form
  - Fetches user information on page load
  - Handles registration submission with all required fields
  - Shows success/error messages

### API Integration Update

- File: `projectfront/src/lib/api.ts`
- Updated `eventAPI.registerForEvent()` function
- Now accepts registration data object with all fields:
  ```typescript
  registerForEvent(eventId, {
    registrationNumber,
    teamName,
    institution,
    remarks,
  });
  ```

## User Flow

1. Student visits the "Your upcoming events" section
2. Clicks "Register Now" button for desired event
3. Registration modal opens with form
4. Auto-filled fields display (Full Name, Email, Phone)
5. Student fills required fields:
   - Registration Number
   - Team Name
   - Institution
6. Optional: Adds remarks
7. Submits registration
8. Backend validates and stores registration
9. Success message displayed
10. Modal closes and registration confirmed

## Validation Rules

### Frontend Validation

- Registration Number: Required
- Team Name: Required
- Institution: Required
- Email & Phone: Auto-populated (read-only)
- Full Name: Auto-populated (read-only)

### Backend Validation

- Event must exist and be published
- Registration deadline must not have passed
- Event capacity must not be full
- User must not already be registered for the event

## Database Record Example

```javascript
{
  id: "uuid",
  userId: "user-uuid",
  userName: "John Doe",
  userEmail: "john@example.com",
  userPhone: "+88 01712345678",
  registrationNumber: "20XX331XXX",
  teamName: "Team Alpha",
  institution: "ABC University",
  eventId: "event-uuid",
  registrationDate: "2026-02-27T00:00:00Z",
  status: "confirmed",
  paymentStatus: "pending",
  remarks: null,
  createdAt: "2026-02-27T00:00:00Z",
  updatedAt: "2026-02-27T00:00:00Z"
}
```

## Files Modified

1. `projectbackend/prisma/schema.prisma` - Schema definition
2. `projectbackend/controllers/eventController.js` - Backend registration handler
3. `projectfront/src/components/ui/event-registration-modal.tsx` - New modal component
4. `projectfront/src/app/student/page.tsx` - Updated student dashboard
5. `projectfront/src/lib/api.ts` - Updated API function

## Testing Checklist

- [ ] Student can navigate to "Your upcoming events"
- [ ] Clicking "Register Now" opens the registration modal
- [ ] Auto-filled fields display correctly (Full Name, Email, Phone)
- [ ] Required field validation works
- [ ] Form submission sends data to backend
- [ ] Backend stores all registration details
- [ ] Success message displays after registration
- [ ] Student cannot register twice for same event
- [ ] Database records contain all required fields

## Notes

- Phone field is optional and only shows if user has phone number on profile
- Registration Number auto-fills from student's ID if available
- All date/time fields are automatically set by system
- Payment status defaults to "paid" if no registration fee, otherwise "pending"
