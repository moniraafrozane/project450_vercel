# Event Registration - Quick Reference

## Required Fields for Event Registration

```
1. Full Name              → Auto-filled from profile
2. Registration No        → Student ID (required)
3. Email Address          → Auto-filled from profile
4. Phone Number           → Auto-filled from profile
5. Team Name              → Required input
6. Institution            → Required input
7. Additional Remarks     → Optional
```

## Implementation Summary

✓ **Database** - Added 3 new fields to EventRegistration model
✓ **Backend** - Updated registerForEvent controller to accept all fields
✓ **Frontend** - Created EventRegistrationModal component with form
✓ **Student Dashboard** - Integrated registration modal
✓ **API** - Updated registerForEvent function signature

## How It Works

1. User clicks "Register Now" on an event
2. Modal opens with pre-filled user info
3. User enters: Registration Number, Team Name, Institution
4. Form validates and submits
5. Backend stores complete registration record
6. Success confirmation shown

## Key Files

| File                           | What Changed                                           |
| ------------------------------ | ------------------------------------------------------ |
| `prisma/schema.prisma`         | Added registrationNumber, teamName, institution fields |
| `eventController.js`           | Updated registerForEvent to capture new fields         |
| `event-registration-modal.tsx` | New component for registration form                    |
| `student/page.tsx`             | Integrated modal and registration flow                 |
| `lib/api.ts`                   | Updated registerForEvent function                      |

## Migration

- Applied: `20260227095604_add_registration_detail_fields`
- Status: ✓ Database synchronized with schema

## Testing

Visit the Student Dashboard and test:

1. Click "Register Now" on any upcoming event
2. Verify auto-filled fields (Name, Email, Phone)
3. Fill in Registration Number, Team Name, Institution
4. Submit and verify success message
5. Try registering again - should fail with "Already registered" message
