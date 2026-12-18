# Identity — Open Questions

Status legend: **blocking** = must be answered before the spec can be approved; **non-blocking** = can be recorded as an assumption.
Answers source: `open-questions-answers.md` (consolidated answer rounds 001–005, project owner, 2026-12-15). Resolved questions are kept as a record.

## Resolved

| ID | Outcome |
| --- | --- |
| IDENT-Q-001 | Device = user-agent + platform + version from the request; no device entity. |
| IDENT-Q-002 | One device per token; revoke-all excludes the token in use. Permission requirement superseded by Q-034 (self-service for own tokens). |
| IDENT-Q-003 | Separately hosted frontend; bearer tokens; client stores them. |
| IDENT-Q-004 | Session storage dropped; Sanctum PATs exclusively. |
| IDENT-Q-005 | RBAC as data (roles, permissions entities); per-token abilities copied from roles at issue. Role list superseded by Q-050/Q-056. |
| IDENT-Q-006 | admin and manager are first-class roles; manager has fewer permissions. |
| IDENT-Q-007 | PIN system-generated, globally unique; email+password retained as fallback. |
| IDENT-Q-008 | Link sent automatically at draft; openable repeatedly, confirmation once; TTL 3 days; resend deactivates the old link; copy/resend limited to admin/manager. Storage form settled by Q-048. |
| IDENT-Q-009 | Draft = `activated_at` null; unusable until activation. |
| IDENT-Q-010 | Confirmation flow: verify/edit personal info → password → generated PIN shown → activation. Delivery settled by Q-044. |
| IDENT-Q-011 | Phone optional, non-unique, normalized. |
| IDENT-Q-012 | `verified_at` dropped; `activated_at` is sufficient. |
| IDENT-Q-013 | Blocked user unusable entirely; all tokens revoked at block; unblock is admin/manager action with audit event. |
| IDENT-Q-014 | Soft delete revokes all tokens; audit history kept; user restorable. |
| IDENT-Q-015 | Lockout client-scoped only, no per-user lockout. PIN-only login requires no other credential. Key settled by Q-047. |
| IDENT-Q-016 | 5 wrong PIN / 5 wrong email+password attempts; counter resets on successful login (either path) or TTL. Window mode settled by Q-039. |
| IDENT-Q-017 | PIN path disabled 2 minutes after fallback triggered; scope settled by Q-032, bucket by Q-053. |
| IDENT-Q-018 | Lockout affects only new authentication attempts; issued tokens unaffected. |
| IDENT-Q-019 | Redis counters with TTL. |
| IDENT-Q-020 | Laravel default bcrypt. |
| IDENT-Q-021 | PIN format rules re-instated by Q-031; digit count settled by Q-045. |
| IDENT-Q-022 | Password: 8–32 chars, ≥1 digit, ≥1 special from `!@#$%^&*()_-+/\|`, case-sensitive; same rules on change/reset. |
| IDENT-Q-023 | Token TTL fixed at issuance; per-type policy settled by Q-038. |
| IDENT-Q-024 | Single-token logout revokes only that token; device considered disconnected; one token per device. |
| IDENT-Q-025 | Error envelope: RFC 7807 problem-details JSON (option A). |
| IDENT-Q-026 | `security_audit_events` append-only table; columns and 14-event minimum catalog as answered; 12-month retention, daily cleanup, restricted access; no PIN/raw identifier stored. |
| IDENT-Q-027 | PascalCase events; `UserCreated` at draft creation, `UserRegistered` at confirmation completion. |
| IDENT-Q-028 | Initialization files are format examples only. |
| IDENT-Q-029 | Option A: peppered HMAC fingerprint for PIN lookup + bcrypt hash for verification. |
| IDENT-Q-030 | PIN one-time display only; not re-viewable after activation. |
| IDENT-Q-031 | System PIN regeneration allowed; format: 6 decimal digits, leading zeroes allowed, no letters/symbols/whitespace, no ascending/descending sequential patterns, no all-identical digits, no simple repeated patterns (e.g. 121212), no denylist PINs. Trigger/delivery settled by Q-044. |
| IDENT-Q-032 | Lockout is client-scoped only. |
| IDENT-Q-033 | Same-device re-login: existing valid token replaced and invalidated by the new one. |
| IDENT-Q-034 | `user.revoke_all` permission dropped; every authenticated user revokes only their own tokens. |
| IDENT-Q-036 | Draft cannot be blocked but can be soft-deleted; blocked can be soft-deleted; state order as introduced. |
| IDENT-Q-037 | Single `name` column. |
| IDENT-Q-038 | Two token types: `employee_access` (TTL 2 h) and `integration_access` (TTL 1 week); integration deferred per Q-049. |
| IDENT-Q-039 | Fixed window; separate counters per credential path. |
| IDENT-Q-040 | Pepper is a cryptographically random key in `.env`; details settled by Q-051. |
| IDENT-Q-041 | Existing tokens revoked on password or PIN change (including regeneration). |
| IDENT-Q-042 | Retention cleanup as a daily scheduled command. |
| IDENT-Q-043 | System actor representation superseded by Q-052 (sentinel value in audit only). |
| IDENT-Q-044 | Self-service `forget PIN` in profile settings; admin/manager can regenerate for a specific user and for themselves. PIN shown once on screen and sent to email at confirmation and on regeneration. Regeneration counts as a PIN change (tokens revoked). Delivery for third-party-triggered regeneration — see IDENT-Q-055. |
| IDENT-Q-045 | Final PIN length: 6 digits. |
| IDENT-Q-046 | Denylist initial contents: `123123`, `321321`; stored as config; developer-maintained. |
| IDENT-Q-047 | Lockout client fingerprint: IP + user-agent. |
| IDENT-Q-048 | Confirmation token stored hashed; exact old links cannot be re-copied; admin/manager resend a new email with a new token (old link deactivated) and may target another email address. "Copy exact link" dropped. Whether the alternate address changes the user's email — see IDENT-Q-054. |
| IDENT-Q-049 | Integration access deferred to future iterations: separate identity/credentials model for trusted external systems, provisioned and authorized by administrator, own token issue/revoke flows, special API routes. Token type reserved, not specified now. |
| IDENT-Q-050 | RBAC mechanism approved as data (DB-backed roles, permission catalog, many-to-many assignments, exactly one role per user, stable IDs, namespaced keys `<module>.<resource>.<action>`, registration must not auto-grant, default-deny, centralized permission checks not role-name checks, Administrator unrestricted, permission changes invalidate caches, no wildcards instead of admin bypass, no speculative permissions). Matrix contents remain open — see IDENT-Q-056/Q-057/Q-058. |
| IDENT-Q-051 | HMAC-SHA-256, hex-encoded fingerprint column with unique index; deterministic fingerprint (same PIN + same key); pepper for lookup only, bcrypt remains verification hash; per-environment separate keys; rotation accepts current + previous key during a window. `.env` key value is a non-blocking implementation detail. |
| IDENT-Q-052 | System actor = sentinel value in audit only (no system user row). |
| IDENT-Q-053 | 2-minute PIN-path disable applies per client + credential-path bucket; the email+password path is not disabled by the PIN-path disable. |
| IDENT-Q-054 | Resend to another email also changes the account's email. Audit coverage open — see IDENT-Q-061. |
| IDENT-Q-055 | Third-party-triggered regeneration: PIN delivered to the target user via email only; admin/manager cannot see it. |
| IDENT-Q-056 | Final role list: Administrator, Manager, Cashier (`sales` disregarded, covered by cashier), Baker, Confectioner, Confectioner-decorator, Courier. `system` dropped as an assignable role but must remain traceable — representation proposed as IDENTITY-DEC-001. |
| IDENT-Q-057 | `identity.users.unblock` confirmed as part of the initial Identity permission set. |
| IDENT-Q-058 | Self-service actions get their own permissions; naming/assignment open — see IDENT-Q-063. |
| IDENT-Q-060 | PIN delivered by email as plaintext, confirmed, no masking; recorded as accepted security risk. |
| IDENT-Q-061 | `UserEmailChanged` added to the audit catalog; covers admin/manager email change on resend and user self-edit of email during confirmation. |
| IDENT-Q-062 | Audit events redefined as `UserBlocked`/`UserUnblocked` (replaces `UserLocked`/`UserUnlocked`; lockout itself remains client-scoped). |
| IDENT-Q-063 | Self-service permission keys confirmed: `identity.profile.view`, `identity.profile.edit`, `identity.profile.regenerate_pin`; seeded assigned to every role by default. `identity.tokens.revoke_own` dropped — self-revoke needs no permission (IDENT-Q-069). |
| IDENT-Q-059 | Authorization caching: **Option B** approved — Redis cache keyed by user, invalidated via per-role version key on role-permission change. Owner chose B over the recommended A. See IDENTITY-DEC-002. |
| IDENT-Q-056b | System actor representation: **Option A** approved — `actor_type` column (`user`/`system`), `actor_user_id` NULL for system actions. See IDENTITY-DEC-001. |
| IDENT-Q-064 | Audit catalog: `UserDeactivated` vs `UserBlocked`/`UserUnblocked` — Resolved: drop `UserDeactivated`; only block and delete exist as actions. |
| IDENT-Q-065 | Permission keys for admin PIN reset and user restore — Resolved: `identity.users.pin_reset`, `identity.users.restore` (restore name is agent proposal; answer confirmed the concept without naming it). |
| IDENT-Q-066 | Timestamps on aggregate roots (User, Role, Permission): `created_at`/`updated_at` added (owner instruction). Audit event keeps `occurred_at` as its single timestamp — no separate `created_at` (agent reading, awaiting confirmation). |

## Open

None.
