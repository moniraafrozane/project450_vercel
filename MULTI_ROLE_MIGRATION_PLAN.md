# Multi-Role Migration Plan

## Overview

Migrate from a "one user row per role" model to a "one user with multiple roles" model.

**Current**: `User` has a single `role Role` field. Same person can exist as 3 separate DB rows (one per role), enforced via `@@unique([email, role])`.

**Target**: `User` has a `roles Role[]` array. One row per person, roles stored as a PostgreSQL array.

---

## Task List

| #   | Task                                | File(s)                    | Status  |
| --- | ----------------------------------- | -------------------------- | ------- |
| 1   | Update Prisma schema                | `schema.prisma`            | ✅ Done |
| 2   | Create & run DB migration           | terminal                   | ✅ Done |
| 3   | Rewrite authController              | `authController.js`        | ✅ Done |
| 4   | Fix authorize middleware            | `middleware/auth.js`       | ✅ Done |
| 5   | Fix eventController role checks     | `eventController.js`       | ✅ Done |
| 6   | Fix committeeController selects     | `committeeController.js`   | ✅ Done |
| 7   | Update frontend User type + helpers | `src/lib/auth.ts`          | ✅ Done |
| 8   | Update API types                    | `src/lib/api.ts`           | ✅ Done |
| 9   | Fix ProtectedRoute check            | `ProtectedRoute.tsx`       | ✅ Done |
| 10  | Fix UserProfile badge rendering     | `UserProfile.tsx`          | ✅ Done |
| 11  | Fix committee page user list        | `admin/committee/page.tsx` | ✅ Done |

---

## Task 1 — Update Prisma Schema

**File**: `projectbackend/prisma/schema.prisma`

### Changes to the `User` model

```prisma
// BEFORE
model User {
  id        String   @id @default(cuid())
  email     String
  studentId String?
  role      Role     @default(student)
  ...
  @@unique([email, role])
  @@unique([studentId, role])
}

// AFTER
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  studentId String?  @unique
  roles     Role[]   @default([student])
  ...
  // Remove the two @@unique compound constraints
}
```

---

## Task 2 — Database Migration

> **Important**: Kill any running `node.exe` processes first to avoid DLL lock errors.

```powershell
taskkill /f /im node.exe 2>$null
Start-Sleep -Seconds 2
cd c:\Users\lenovo\Desktop\project450\projectbackend
npx prisma migrate dev --name multi_role_user
```

When prompted for custom migration SQL, use the following SQL to merge duplicate rows:

```sql
-- Step 1: Add new roles array column
ALTER TABLE "User" ADD COLUMN "roles" "Role"[] NOT NULL DEFAULT ARRAY['student'::"Role"];

-- Step 2: Populate roles from existing role column
UPDATE "User" SET "roles" = ARRAY["role"];

-- Step 3: For each email that has multiple rows, merge roles into the first row
UPDATE "User" u1
SET "roles" = (
  SELECT array_agg(DISTINCT r."role")
  FROM "User" r
  WHERE r."email" = u1."email"
)
WHERE u1."id" = (
  SELECT MIN(id) FROM "User" u2 WHERE u2."email" = u1."email"
);

-- Step 4: Delete duplicate rows (keep only the one with merged roles)
DELETE FROM "User"
WHERE "id" NOT IN (
  SELECT MIN(id) FROM "User" GROUP BY "email"
);

-- Step 5: Drop old role column and compound unique constraints
ALTER TABLE "User" DROP CONSTRAINT IF EXISTS "User_email_role_key";
ALTER TABLE "User" DROP CONSTRAINT IF EXISTS "User_studentId_role_key";
ALTER TABLE "User" DROP COLUMN "role";

-- Step 6: Add new unique constraints
ALTER TABLE "User" ADD CONSTRAINT "User_email_key" UNIQUE ("email");
ALTER TABLE "User" ADD CONSTRAINT "User_studentId_key" UNIQUE ("studentId");
```

After migration:

```powershell
npx prisma generate
```

---

## Task 3 — Rewrite authController.js

**File**: `projectbackend/controllers/authController.js`

### `register` function

Instead of always creating a new user, check if a user with that email already exists. If yes, add the new role to their `roles[]` array. If no, create a new user.

```js
// BEFORE (simplified)
const user = await prisma.user.create({
  data: { name, email, password: hashedPassword, role, studentId },
});

// AFTER
let user = await prisma.user.findUnique({ where: { email } });

if (user) {
  // User exists — add role if not already present
  if (user.roles.includes(role)) {
    return res
      .status(400)
      .json({ success: false, message: "Already registered with this role" });
  }
  user = await prisma.user.update({
    where: { email },
    data: { roles: { push: role } },
  });
} else {
  // New user
  user = await prisma.user.create({
    data: { name, email, password: hashedPassword, roles: [role], studentId },
  });
}
```

### `login` function

```js
// BEFORE
const user = await prisma.user.findFirst({
  where: { email, role },
});

// AFTER
const user = await prisma.user.findUnique({
  where: { email },
});

if (!user || !user.roles.includes(role)) {
  return res
    .status(401)
    .json({ success: false, message: "Invalid credentials" });
}
```

### `sendTokenResponse` / JWT payload

```js
// BEFORE
const token = jwt.sign({ id: user.id, role: user.role }, process.env.JWT_SECRET, ...);
res.json({ ..., role: user.role });

// AFTER
const token = jwt.sign({ id: user.id, roles: user.roles }, process.env.JWT_SECRET, ...);
res.json({ ..., roles: user.roles });
```

### All Prisma `select` blocks in authController

Change every `role: true` → `roles: true`.

---

## Task 4 — Fix authorize Middleware

**File**: `projectbackend/middleware/auth.js`

```js
// BEFORE
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ ... });
    }
    next();
  };
};

// AFTER
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!req.user.roles.some(r => roles.includes(r))) {
      return res.status(403).json({ ... });
    }
    next();
  };
};
```

Also update `protect` middleware — when attaching user to `req.user`, ensure `roles` is included in the DB select (not `role`).

---

## Task 5 — Fix eventController.js

**File**: `projectbackend/controllers/eventController.js`

Three lines to change:

```js
// BEFORE (lines 225, 261, 448)
if (req.user.role !== 'admin') { ... }

// AFTER
if (!req.user.roles.includes('admin')) { ... }
```

---

## Task 6 — Fix committeeController.js

**File**: `projectbackend/controllers/committeeController.js`

Six `include`/`select` blocks that reference `role: true`:

```js
// BEFORE
select: { id: true, name: true, email: true, role: true }

// AFTER
select: { id: true, name: true, email: true, roles: true }
```

---

## Task 7 — Update Frontend User Type + Helpers

**File**: `projectfront/src/lib/auth.ts`

### User type

```ts
// BEFORE
export interface User {
  id: string;
  name: string;
  email: string;
  role: 'student' | 'admin' | 'society';
  ...
}

// AFTER
export interface User {
  id: string;
  name: string;
  email: string;
  roles: ('student' | 'admin' | 'society')[];
  ...
}
```

### `hasRole()`

```ts
// BEFORE
export const hasRole = (user: User | null, role: string): boolean => {
  return user?.role === role;
};

// AFTER
export const hasRole = (user: User | null, role: string): boolean => {
  return user?.roles?.includes(role as any) ?? false;
};
```

### `getRedirectPath()`

```ts
// BEFORE
export const getRedirectPath = (user: User): string => {
  switch (user.role) {
    case "admin":
      return "/admin";
    case "society":
      return "/society";
    default:
      return "/student";
  }
};

// AFTER
export const getRedirectPath = (user: User): string => {
  const roles = user.roles ?? [];
  if (roles.includes("admin")) return "/admin";
  if (roles.includes("society")) return "/society";
  return "/student";
};
```

---

## Task 8 — Update API Types

**File**: `projectfront/src/lib/api.ts`

```ts
// BEFORE
export interface UserListItem {
  id: string;
  name: string;
  email: string;
  role: string;
}

// AFTER
export interface UserListItem {
  id: string;
  name: string;
  email: string;
  roles: string[];
}
```

Also update `CommitteeMember.user`:

```ts
// BEFORE
user: { id: string; name: string; email: string; role: string };

// AFTER
user: { id: string; name: string; email: string; roles: string[] };
```

---

## Task 9 — Fix ProtectedRoute.tsx

**File**: `projectfront/src/components/auth/ProtectedRoute.tsx`

```tsx
// BEFORE
if (!allowedRoles.includes(user.role)) { ... }

// AFTER
if (!user.roles?.some(r => allowedRoles.includes(r))) { ... }
```

---

## Task 10 — Fix UserProfile.tsx

**File**: `projectfront/src/components/auth/UserProfile.tsx`

```tsx
// BEFORE
<Badge>{user.role}</Badge>;

// AFTER
{
  user.roles?.map((role) => <Badge key={role}>{role}</Badge>);
}
```

---

## Task 11 — Fix Committee Page User List

**File**: `projectfront/src/app/admin/committee/page.tsx`

In the Add Member dialog where user list items are rendered:

```tsx
// BEFORE
<span>{u.role}</span>

// AFTER
<span>{u.roles?.join(', ')}</span>
```

---

## Execution Order

1. **Task 1** → Schema change
2. **Task 2** → Run migration + `prisma generate`
3. **Tasks 3–6** → Backend changes (authController, middleware, eventController, committeeController)
4. **Tasks 7–11** → Frontend changes (auth.ts, api.ts, ProtectedRoute, UserProfile, committee page)

> Always complete schema + migration before backend changes, and backend before frontend, to avoid type mismatches.

---

## Notes

- Login/register page forms still send a single `role` string to the backend — this is intentional and correct. The backend `register` function receives it and adds it to the `roles[]` array.
- The JWT token will now contain `roles[]` instead of `role`. Sessions created before migration will be invalid — users will need to log in again.
- The `site-header.tsx` role-selector modal (which navigates to `?role=X`) does not need changes.
