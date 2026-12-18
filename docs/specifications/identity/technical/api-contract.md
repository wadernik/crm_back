---
id: IDENTITY-TC-001
name: Identity API contract
version: 0.1.0
status: draft
updated_at: 2026-12-15
---

# API contract

## Error envelope (approved, IDENT-Q-025 — Option A)

All errors are RFC 7807 problem-details JSON:

```json
{
  "type": "https://<docs-url>/errors/invalid-pin",
  "title": "Invalid PIN",
  "status": 401,
  "detail": "…",
  "instance": "/api/auth/pin"
}
```

`type` values are stable identifiers per error class; `instance` is the request path. Lockout responses use HTTP 429 with the same envelope.

## Endpoints (proposed shapes — awaiting approval; behavior is approved in the feature specs)

### Authentication

| Method | Path | Notes |
| --- | --- | --- |
| POST | `/api/auth/pin` | PIN-only login; body: `pin`. |
| POST | `/api/auth/login` | fallback email+password; body: `email`, `password`. |
| POST | `/api/auth/logout` | revokes only the used token (Q-024). Authenticated. |
| DELETE | `/api/auth/tokens` | revoke all own tokens except the one in use (Q-002/Q-034). Authenticated. |

### Registration (confirmation, public by link token)

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/registration/links/{token}` | open link, unlimited reads; 404/410 after TTL or deactivation (Q-008). |
| POST | `/api/registration/links/{token}/confirm-details` | step 1: verify/edit name, phone, email (Q-010). |
| POST | `/api/registration/links/{token}/confirm-password` | step 2: set password (Q-010). |
| POST | `/api/registration/links/{token}/complete` | step 3: generate PIN (rules), show once, send email, activate (Q-010/Q-044). |
| POST | `/api/registration/links/{token}/resend` | admin/manager only; new token, old deactivated; may change account email (Q-048/Q-054). |

### Users (permission-gated per `feature/rbac.md`)

Standard CRUD + `POST /api/users/{id}/block`, `POST /api/users/{id}/unblock` (`identity.users.unblock`, Q-057), `DELETE /api/users/{id}` (soft), `POST /api/users/{id}/restore` (`identity.users.restore`, IDENT-Q-065), `POST /api/users/{id}/pin/reset` (`identity.users.pin_reset`, IDENT-Q-065). Self-service: `GET/PATCH /api/profile` (`identity.profile.view/edit`), `POST /api/profile/pin/regenerate` (`identity.profile.regenerate_pin`).

### Roles

`GET/POST /api/roles`, `GET/PATCH /api/roles/{id}`, `POST /api/roles/{id}/permissions` (`identity.roles.*`, `identity.roles.assign_permissions`), `DELETE /api/roles/{id}`.

## Auth middleware

- Guard: Sanctum only (Q-005 round 1). Bearer PAT; 401 when absent/expired; 403 on permission denial (default-deny, Q-050).
- Device fingerprint (IP + UA + platform/version) computed per request for token matching and lockout keying (Q-001/Q-047).

## Integration endpoints

Reserved for future iterations (Q-049); no contract now.
