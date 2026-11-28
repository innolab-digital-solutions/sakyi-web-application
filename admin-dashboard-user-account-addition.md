# Admin Dashboard — User Account Sign-In Options (Apple) Addition

This document is for **admin web developers**. It explains what changed in the admin User Account APIs after Apple Sign In was added on mobile, what response fields increased, and what the dashboard UI should display or update.

Admin auth itself is unchanged (email/password only). This addition is about **showing how each user can sign in** (password / Google / Apple) on user list and detail screens.

---

## 1. Summary of backend change

| Item | Detail |
|------|--------|
| What changed | `sign_in_options` on admin `UserResource` gained `apple` |
| Affected endpoints | User **index**, **show**, **store**, **update** responses (same resource) |
| Breaking? | **Additive only** — existing fields unchanged |
| New admin endpoints? | **No** — no new routes for Apple |
| Filters? | **No** new query filter for Apple/Google yet (`search`, `status`, `role` unchanged) |

Previously:

```json
"sign_in_options": {
  "email_password": "set",
  "google": "not_connected"
}
```

Now:

```json
"sign_in_options": {
  "email_password": "set",
  "google": "not_connected",
  "apple": "connected"
}
```

---

## 2. APIs involved (unchanged paths)

Base prefix:

```text
/v1/web/admin
```

All require admin Sanctum auth (`Authorization: Bearer …`) and existing user permissions.

| Method | Path | Name | Notes |
|--------|------|------|-------|
| `GET` | `/v1/web/admin/users` | List users | Paginated; each row includes `sign_in_options` |
| `GET` | `/v1/web/admin/users/{id}` | User detail | Includes `sign_in_options` |
| `POST` | `/v1/web/admin/users` | Create user | Response includes `sign_in_options` |
| `PUT`/`PATCH` | `/v1/web/admin/users/{id}` | Update user | Response includes `sign_in_options` |
| `DELETE` | `/v1/web/admin/users/{id}` | Soft delete | No body change related to Apple |
| `POST` | `/v1/web/admin/users/{id}/restore` | Restore | — |
| `DELETE` | `/v1/web/admin/users/{id}/force` | Force delete | — |

**Not affected:** `/v1/web/admin/auth/login`, `/auth/me`, `/auth/logout` (admin login user resource does **not** expose mobile `sign_in_options`).

---

## 3. Response shape — `sign_in_options`

Returned on every user object in list/detail/create/update success payloads.

```ts
type SignInOptions = {
  email_password: 'set' | 'not_set';
  google: 'connected' | 'not_connected';
  apple: 'connected' | 'not_connected';
};
```

| Field | Values | Meaning |
|-------|--------|---------|
| `email_password` | `set` / `not_set` | User has a password credential |
| `google` | `connected` / `not_connected` | Google OAuth linked to this account |
| `apple` | `connected` / `not_connected` | Apple Sign In linked to this account |

### Semantics admins should understand

- A user can have **multiple** options at once (e.g. password + Google + Apple).
- Mobile users who only used Apple may show:
  - `email_password: "not_set"`
  - `apple: "connected"`
- Same email linking (mobile): if someone already had password/Google and later signed in with Apple using the same email, Apple becomes `connected` without creating a second user.
- Admin-created users via dashboard usually start as:
  - `email_password: "set"` (if password provided)
  - `google: "not_connected"`
  - `apple: "not_connected"`
  until the person connects social login from the mobile app.

There is **no admin API** to manually connect/disconnect Apple or Google today. Status is read-only from linked external providers.

---

## 4. Example: list users

### Request

```http
GET /v1/web/admin/users?per_page=10&search=&status=&role=
Authorization: Bearer {admin_access_token}
Accept: application/json
```

Existing query params (unchanged):

| Param | Description |
|-------|-------------|
| `per_page` | Page size (default `10`) |
| `search` | Name/email search |
| `status` | Account status filter |
| `role` | Role filter |

### Response (abbreviated)

```json
{
  "status": "success",
  "message": "Users retrieved successfully.",
  "data": [
    {
      "id": 42,
      "client_code": "SK-00042",
      "name": "Jane Client",
      "email": "jane@example.com",
      "picture_url": "https://...",
      "status": "active",
      "account_status": "active",
      "deleted_at": null,
      "sign_in_options": {
        "email_password": "set",
        "google": "connected",
        "apple": "connected"
      },
      "actions": {
        "deletable": true,
        "delete_block_reason": null,
        "restorable": false,
        "restore_block_reason": "Only soft-deleted accounts can be restored.",
        "force_deletable": false,
        "force_delete_block_reason": "Soft-delete the account first before permanent deletion.",
        "force_delete_blockers": []
      },
      "role": "Client",
      "last_login_at": "2026-11-28T10:00:00.000000Z",
      "timestamps": {
        "created_at": "...",
        "updated_at": "...",
        "deleted_at": null
      }
    }
  ],
  "meta": {
    "pagination": {
      "per_page": 10,
      "total": 1
    }
  }
}
```

Only **new** field under each user: `sign_in_options.apple`.

---

## 5. Example: show user

### Request

```http
GET /v1/web/admin/users/42
Authorization: Bearer {admin_access_token}
Accept: application/json
```

### Response (abbreviated)

```json
{
  "status": "success",
  "message": "User retrieved successfully.",
  "data": {
    "id": 42,
    "name": "Jane Client",
    "email": "jane@example.com",
    "sign_in_options": {
      "email_password": "not_set",
      "google": "not_connected",
      "apple": "connected"
    },
    "role": "Prospect",
    "status": "pending",
    "account_status": "pending"
  }
}
```

Same `UserResource` as list rows — keep list and detail UI types in sync.

---

## 6. Create / update responses

`POST /users` and `PUT|PATCH /users/{id}` also return `UserResource`, so they include the new `apple` key.

Example after creating a password user:

```json
"sign_in_options": {
  "email_password": "set",
  "google": "not_connected",
  "apple": "not_connected"
}
```

No request-body changes for create/update related to Apple. You still cannot set Apple linkage from the admin form.

---

## 7. What the admin frontend should update

### 7.1 TypeScript / API types

Extend user types wherever `sign_in_options` is modeled:

```ts
sign_in_options: {
  email_password: 'set' | 'not_set';
  google: 'connected' | 'not_connected';
  apple: 'connected' | 'not_connected'; // NEW
};
```

If your client assumed only two keys, update Zod/Yup/OpenAPI types so validation does not strip or fail on `apple`.

### 7.2 User list table

If you already show Google / password badges or icons, add Apple the same way.

Suggested labels:

| Value | UI |
|-------|----|
| `email_password: set` | Password |
| `google: connected` | Google |
| `apple: connected` | Apple |
| `*_not_set` / `*_not_connected` | Hide badge, show “—” , or muted “Not connected” |

Recommended list column: **Sign-in methods** (chips for each connected/set option).

### 7.3 User detail / account drawer

Show a “Sign-in options” section:

- Email & password: Set / Not set  
- Google: Connected / Not connected  
- Apple: Connected / Not connected  

Read-only. No connect/disconnect actions on admin.

### 7.4 Empty / social-only accounts

Do not assume every user has a password. Mobile Apple/Google sign-up can create users with `email_password: "not_set"`. Password reset UX in admin (if any) should account for that.

### 7.5 Filtering / search

Backend does **not** yet support `?apple=connected` or `?provider=apple`.  
If product needs “filter users with Apple”, that requires a future API change — do not invent query params on the client.

---

## 8. Migration checklist for the web app

1. Update shared `User` / `AdminUser` types with `sign_in_options.apple`.
2. Update user list column / badges to include Apple.
3. Update user detail “sign-in options” panel.
4. Ensure create/edit forms do not break when response includes `apple` (ignore unknown keys or type them).
5. Smoke-test:
   - User with only password → Apple `not_connected`
   - User linked via mobile Apple → Apple `connected`
   - User with Google + Apple → both `connected`
6. Confirm soft-deleted users still return `sign_in_options` (resource still includes it; `status` may be `deleted`).

---

## 9. What you do **not** need to build

| Item | Status |
|------|--------|
| Admin “Sign in with Apple” button | Not applicable (admin uses email/password) |
| Admin Apple OAuth routes | None |
| Request payload fields for Apple on create/update | None |
| Disconnect Apple from admin | Not supported |
| New permissions / gates for Apple | None — same `viewAny` / user CRUD policies |

---

## 10. Related mobile behavior (context only)

Mobile clients use:

- `GET /v1/mobile/auth/apple/redirect`
- Backend callback + deep link
- Mobile `/v1/mobile/auth/me` also returns `sign_in_options.apple`

Admin dashboard only **observes** the resulting linkage via user resources. For mobile integration details, see `mobile-apple-sign-in-integration.md`.

---

## 11. Quick QA for admin web

| Case | Expected `sign_in_options` |
|------|----------------------------|
| Brand-new admin-created user with password | `email_password: set`, `google/apple: not_connected` |
| Mobile Apple-only account | `email_password: not_set`, `apple: connected` |
| Same email later linked Apple on existing password user | `email_password: set`, `apple: connected` |
| Google already connected, then Apple linked | `google: connected`, `apple: connected` |
| List + detail pages | Both show the same Apple status |

If list shows Apple correctly but detail does not (or vice versa), the UI is likely using two different mappers — both endpoints share the same resource contract.
