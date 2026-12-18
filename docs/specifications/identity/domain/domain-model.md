---
id: IDENTITY-DM-001
name: Identity domain model — aggregates and invariants
version: 0.1.0
status: approved
updated_at: 2026-12-18
---

# Domain model

## Ubiquitous language

| Term | Meaning |
| --- | --- |
| Draft account | User record created by admin/manager, `activated_at` null; unusable until activation (Q-009). |
| Device | Request fingerprint: IP + user-agent + platform + version; no device entity (Q-001/Q-047). |
| PIN | 6-digit system-generated numeric credential, globally unique (Q-007/Q-045). |
| Fingerprint | Deterministic HMAC-SHA-256 of (PIN + pepper), hex — lookup key (DEC-001, Q-051). |
| Access token | Sanctum personal access token, type + TTL policy + device + abilities snapshot (Q-004/Q-023/Q-038). |
| Permission | Namespaced `<module>.<resource>.<action>` DB record; not auto-granted (Q-050). |
| Audit event | Append-only security-audit record; system actions attributed via `actor_type` (Q-026, DEC-001). |

## Aggregates

### User (aggregate root)

Fields: id, name (single column, Q-037), email (unique), phone (optional, normalized, non-unique, Q-011), password_hash (bcrypt, Q-020), pin_hash (bcrypt, verification), pin_fingerprint (HMAC hex, lookup), role (exactly one, Q-050), activated_at, blocked_at, deleted_at (soft delete, Q-014), created_at, updated_at (IDENT-Q-066).

Invariants:
1. Email unique per account.
2. PIN fingerprint unique globally.
3. Exactly one role at a time (Q-050).
4. State machine: draft (`activated_at` null) → active; active ⇄ blocked; any → deleted (soft). Draft cannot be blocked; blocked can be soft-deleted (Q-036).
5. Draft/blocked/deleted users cannot authenticate (Q-009/Q-013).
6. Block, delete, or credential change (password/PIN incl. regeneration) ⇒ revoke all tokens of the user (Q-013/Q-014/Q-041/Q-044).
7. PIN and raw account identifiers are never stored in audit events (Q-026); PIN plaintext is never stored — hash + fingerprint only (Q-029/DEC-001).

### Role (aggregate root)

Fields: stable id, name, created_at, updated_at (IDENT-Q-066). Permissions assigned many-to-many. New roles addable without infra changes; identifiers stable; names never hardcoded in checks (Q-050). Deleting/deactivating a role must not leave users in an invalid authorization state.

### Permission (aggregate root)

Fields: unique key, name, description, owning module, created_at, updated_at (IDENT-Q-066). Exists unassigned; registered per module; registration never auto-grants (Q-050).

### AccessToken (aggregate root)

Fields: id, user, type (`employee_access` now), device fingerprint, abilities snapshot at issue (Q-005), expires_at fixed at issue (Q-023), revoked state.

Invariants:
1. One active token per user+device (Q-024); re-login replaces the valid token (Q-033).
2. Logout revokes only the used token (Q-024).
3. Revoke-all excludes the token in use and only ever affects the user's own tokens (Q-002/Q-034).
4. Revocation set: block, delete, credential change, logout of that token, replacement (Q-033/Q-041).

### SecurityAuditEvent (append-only)

Append-only record; the application inserts but never updates or deletes via ordinary flows; cleanup only via the dedicated maintenance process (Q-026). Columns per approved catalog (Q-026) plus `actor_type` (`user`/`system`, DEC-001). `occurred_at` is its single timestamp — no separate `created_at` (IDENT-Q-066). Access restricted to authorized administrators/security personnel via a special permission (Q-026 — the permission key itself is not yet named).

## Domain events (in-process only, Q-027)

`UserCreated` (draft creation), `UserRegistered` (confirmation completion), plus the audit catalog events. No publication to RabbitMQ until another module needs it. Full catalogs in `domain/events.md`.
