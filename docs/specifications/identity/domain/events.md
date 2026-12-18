---
id: IDENTITY-EV-001
name: Identity event catalogs
version: 0.1.0
status: approved
updated_at: 2026-12-18
---

# Event catalogs

Three catalogs, per approved decision (round 1, item 14): **domain events**, **security audit events**, **integration events**. All in-process only until another module requires publication (no RabbitMQ yet). PascalCase naming (IDENT-Q-027).

## 1. Domain events

Emitted inside the process; the canonical names shared with the audit catalog:

- `UserCreated` — draft creation (IDENT-Q-027).
- `UserRegistered` — confirmation completion, which is also activation: after successful registration the account is active. `UserActivated` is merged into it and dropped (IDENT-Q-067).
- `UserEmailChanged` — email change: admin/manager resend target or user self-edit during confirmation (IDENT-Q-061).
- `UserPinChanged` — user changes their own PIN, `change_method: self_service | administrator` (IDENT-Q-044).
- `UserPinReset` — administrator resets another user's PIN.
- `UserRoleChanged` — role change, with `old_role_id`, `new_role_id` (IDENT-Q-026).
- `UserPermissionChanged` — permission assignment change, old/new (IDENT-Q-026).

## 2. Security audit events (append-only table `security_audit_events`)

Minimum catalog (IDENT-Q-026, as amended):

| Event | Trigger | Payload |
| --- | --- | --- |
| `UserLoginSucceeded` | successful PIN auth | auth_method, token_id |
| `UserLoginFailed` | failed attempt | reason: invalid_pin, account_inactive, account_locked, unknown_user |
| `UserLoggedOut` | explicit logout received | token_id, logout_method |
| `AccessTokenIssued` | token created | token_id, token_type, expires_at |
| `AccessTokenRevoked` | token revoked | token_id, revocation_reason |
| `UserCreated` | draft created | target_user_id |
| `UserRegistered` | confirmation completion = activation (IDENT-Q-067) | target_user_id |
| `UserEmailChanged` | email change | target_user_id (IDENT-Q-061) |
| `UserBlocked` | account blocked (replaces `UserLocked`, IDENT-Q-062) | target_user_id, reason |
| `UserUnblocked` | block removed | target_user_id |
| `UserPinChanged` | PIN changed | change_method |
| `UserPinReset` | admin resets another user's PIN (`identity.users.pin_reset`, IDENT-Q-065) | target_user_id |
| `UserRoleChanged` | role change | old_role_id, new_role_id |
| `UserPermissionChanged` | permission change | old_permissions, new_permissions |

Audit rules (approved, IDENT-Q-026):
- Record every failed attempt, including unknown users (`user_id` null); never store the submitted PIN or raw account identifier.
- Logout recorded only when actually received.
- Role changes record previous and new role plus the actor.
- System-initiated actions: `actor_type = 'system'`, `actor_user_id` NULL (IDENTITY-DEC-001).
- Retention 12 months, daily cleanup command (IDENT-Q-026/Q-042), restricted access, no modification/deletion by ordinary flows.

## 3. Integration events

Deferred — defined when a consuming module exists (round 1, item 14).
