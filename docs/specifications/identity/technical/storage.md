---
id: IDENTITY-TC-002
name: Identity storage schema
version: 0.1.0
status: approved
updated_at: 2026-12-18
---

# Storage (PostgreSQL)

Skeleton `users`/`sessions` tables are superseded here: `sessions` is dropped from scope (IDENT-Q-004); `users` is extended. Assumptions marked here were approved together with this specification on 2026-12-18; approved facts cite decisions.

## users

| Column | Notes | Source |
| --- | --- | --- |
| id | PK | — |
| name | single column | Q-037 |
| email | unique | Q-011 |
| phone | nullable, normalized, non-unique | Q-011 |
| password_hash | bcrypt | Q-020/Q-022 |
| pin_hash | bcrypt verification hash | DEC-001/Q-051 |
| pin_fingerprint | hex HMAC-SHA-256, **unique index** (lookup) | DEC-001/Q-051 |
| role_id | FK roles, exactly one per user | Q-050 |
| activated_at | nullable; null = draft | Q-009/Q-012 |
| blocked_at | nullable | Q-013 |
| deleted_at | soft delete | Q-014 |
| created_at / updated_at | — | — |

No `remember_token`, no `email_verified_at`/`verified_at` (Q-012; skeleton default dropped — assumption).

## roles / permissions / role_permissions

- `roles`: stable id, name unique, created_at, updated_at (IDENT-Q-066). Seeded with the seven approved roles (Q-056).
- `permissions`: key unique, name, description, module, created_at, updated_at (IDENT-Q-066). Seeded with the initial Identity set (Q-050/Q-057/Q-063); self-service keys assigned to every role via seed (Q-063).
- `role_permissions`: many-to-many pivot (Q-050).

## personal_access_tokens (Sanctum, extended)

Sanctum base columns plus (assumptions — pending approval): `type` — **PostgreSQL enum** (`employee_access`; `integration_access` reserved in the value set for the deferred integration iteration, Q-049) (IDENTITY-Q-068), `device_fingerprint`, `abilities_snapshot` (JSON at issue, Q-005), `expires_at` (fixed at issue, Q-023), `revoked_at` + `revocation_reason` — **revocation must keep the row** so `AccessTokenRevoked` can reference `token_id`; plain Sanctum deletes rows on revoke, so soft-revocation is an assumption requiring approval (Q-026 requires token_id references).

## registration_links

`id`, `user_id`, `token_hash` unique (hashed, no plaintext copy — Q-048), `expires_at` (TTL 3 days, Q-008), `confirmed_at` (single confirmation, Q-008), `deactivated_at` (resend deactivates, Q-008).

## security_audit_events

Append-only (Q-026): columns exactly as approved catalog — `id` (UUID/ULID), `event_type`, `occurred_at`, `user_id`, `actor_user_id`, `ip_address` (`inet`), `user_agent` (length-limited), `token_id`, `metadata` JSONB — **plus `actor_type`, a PostgreSQL enum** (`user`/`system`) per IDENTITY-DEC-001 and IDENTITY-Q-068. Application inserts only; cleanup exclusively by the maintenance process. Access restricted to authorized administrators/security personnel via a special permission (Q-026).

## Pepper

`IDENTITY_PEPPER_KEY` in `.env` (git-ignored; `.example` placeholder; production from vault per README §1), cryptographically random, per-environment separate keys; rotation accepts current + previous key during a rotation window (Q-040/Q-051). Key generation method (`openssl rand -hex 32`) is an implementation assumption.
