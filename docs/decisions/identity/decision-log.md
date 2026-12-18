# Identity — Decision Log

Chronological record of approved, rejected, and superseded decisions. Entries are added only on explicit project-owner approval; none recorded yet.

| ID | Decision | Status | Date | Reference |
| --- | --- | --- | --- | --- |
| IDENT-Q-001 | Device = user-agent + platform + version request fingerprint; no device entity | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-002 | One device per token; revoke-all excludes current token; `user.revoke_all` permission | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-003 | Separately hosted frontend, bearer tokens stored client-side | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-004 | No Laravel session storage; Sanctum PATs exclusively | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-005 | RBAC modelled as data (roles, permissions); abilities copied from roles at issue; role list fixed for v1 | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-006 | admin and manager are first-class roles; manager has fewer permissions | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-007 | PINs system-generated and globally unique; shown at confirmation, not user-chosen; email+password retained as fallback | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-008 | Confirmation link: automatic at draft, openable repeatedly, confirmation once, TTL 3 days, resendable (old deactivated), copyable by admin/manager | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-009 | Draft state = `activated_at` null; unusable until activation | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-010 | Confirmation flow: verify/edit personal info → password → generated PIN shown → activation | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-011 | Phone optional and non-unique, normalized; first/last name collapsed to `name` | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-012 | `verified_at` dropped; `activated_at` suffices | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-013 | Blocked user unusable entirely; tokens revoked at block; unblock by admin/manager with audit event | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-014 | Soft delete revokes tokens; audit history kept; user restorable | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-015 | Lockout client-scoped (IP + user-agent) only; no per-user lockout; PIN-only login needs no other credential | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-016 | 5 attempts per path, 1-minute window, 2-minute timeout; counter resets on success or TTL | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-017 | PIN path disabled 2 minutes after fallback — scope contradicts Q-015/019, unresolved via IDENT-Q-032 | Partially approved (scope open) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-018 | Lockout affects only new authentication attempts | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-019 | Redis counters with TTL; single client-scope bucket | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-020 | Laravel default bcrypt for password (supersedes earlier argon2id answer) | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-021 | PIN format rule dropped because PINs are system-generated | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-022 | Password rules: 8–32 chars, ≥1 digit, ≥1 special from `!@#$%^&*()_-+/\|`, case-sensitive, same on change/reset | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-023 | Token TTL 2 h fixed at issuance; per-token-type policy configurable | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-024 | Single-token logout revokes only the used token; one token per device | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-025 | Error envelope: RFC 7807 problem-details JSON | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-026 | `security_audit_events` append-only table; 14-event minimum catalog; 12-month retention, daily cleanup, restricted access | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-027 | PascalCase event names; `UserCreated` at draft, `UserRegistered` at confirmation completion | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-028 | Initialization files (DEC-001..004) are format examples only, not recorded decisions | Confirmed | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-029 | PIN storage: peppered HMAC fingerprint for lookup + bcrypt hash for verification (Option A) | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-030 | PIN one-time display only; not re-viewable after activation | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-031 | System PIN regeneration allowed; 6-digit format rules with pattern bans and maintained denylist (trigger/display open — Q-044; 5-vs-6 digits contradiction — Q-045) | Approved (open sub-items) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-032 | Lockout remains client-scoped only (key composition open — Q-047) | Approved (scope) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-033 | Same-device re-login replaces and invalidates the existing valid token | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-034 | `user.revoke_all` permission dropped; every authenticated user revokes only their own tokens; permission mechanism approved, role matrix pending (Q-050) | Approved (open sub-items) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-036 | Draft cannot be blocked but can be soft-deleted; blocked can be soft-deleted; state order confirmed | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-037 | Single `name` column confirmed | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-038 | Token types: `employee_access` (2 h) and `integration_access` (1 week) by purpose/lifecycle | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-039 | Fixed window; separate counters per credential path | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-040 | Pepper is a cryptographically random key stored in `.env`; management details pending confirmation (Q-051) | Approved (open sub-items) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-041 | Existing tokens revoked on password or PIN change | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-042 | Audit retention cleanup runs as a daily scheduled command | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-043 | Special reserved ID for the system actor (form open — Q-052) | Approved (open sub-items) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-044 | Self-service `forget PIN` in profile settings; admin/manager can regenerate for a specific user and themselves; PIN shown once and sent to email at confirmation and on regeneration; regeneration revokes tokens as a change | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-045 | Final PIN length: 6 digits (supersedes earlier 5-digit answer) | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-046 | PIN denylist: `123123`, `321321` initially; config-based; developer-maintained | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-047 | Lockout client fingerprint: IP + user-agent (supersedes UA-only reading) | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-048 | Confirmation token stored hashed; no exact-link copy; admin/manager resend with a new token (old deactivated), may target another email address (question open — Q-054) | Approved (open sub-items) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-049 | Integration access deferred: separate trusted-integration identities provisioned by administrator, own credentials and token flows, special API routes; token type reserved for future iterations | Approved (deferred) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-050 | RBAC mechanism approved as DB-backed data: roles, permission catalog with namespaced keys, many-to-many assignments, exactly one role per user, default-deny, centralized permission checks, Administrator unrestricted, cache invalidation required, no speculative permissions; role matrix contents remain open | Approved (mechanism) | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-051 | HMAC-SHA-256 peppered deterministic fingerprint, hex column with unique index, lookup-only; bcrypt remains verification; per-environment keys; rotation accepts current + previous key | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-052 | System actor represented as sentinel value in audit only, no system user row (supersedes Q-043 form) | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-053 | 2-minute PIN-path disable scoped per client + credential-path bucket | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-054 | Resend to another email also changes the account's email | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-055 | Third-party-triggered PIN regeneration: delivered to target user via email only; admin/manager cannot see the PIN | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-056 | Final role list: Administrator, Manager, Cashier, Baker, Confectioner, Confectioner-decorator, Courier; `sales` disregarded; `system` dropped as assignable role, remains traceable (representation proposed as IDENTITY-DEC-001) | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-057 | `identity.users.unblock` added to the initial Identity permission set | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-058 | Self-service actions get their own permissions (naming/assignment open — Q-063) | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-060 | PIN delivered by email as plaintext, no masking; accepted security risk | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-061 | `UserEmailChanged` added to audit catalog; covers resend-driven email change and self-edit during confirmation | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-062 | Audit events redefined as `UserBlocked`/`UserUnblocked` (replaces `UserLocked`/`UserUnlocked`) | Approved | 2026-12-15 | open-questions-answers.md |
| IDENT-Q-063 | Self-service permission keys `identity.profile.view/edit/regenerate_pin`, `identity.tokens.revoke_own`; seeded to every role | Approved | 2026-12-15 | open-questions-answers.md |
| IDENTITY-DEC-001 | System actor representation: `actor_type` column, `actor_user_id` NULL for system actions (Option A) | Accepted | 2026-12-15 | proposals/IDENTITY-DEC-001.md |
| IDENTITY-DEC-002 | Authorization caching: Option B — Redis cache keyed by user with per-role version-key invalidation (owner chose B over recommended A) | Accepted | 2026-12-15 | proposals/IDENTITY-DEC-002.md |
| IDENT-Q-064 | `UserDeactivated` dropped from the audit catalog; only block and delete exist as actions | Approved | 2026-12-15 | open-questions-answers.md (round 6) |
| IDENT-Q-065 | Admin PIN reset and user restore get permission keys; `identity.users.pin_reset`, `identity.users.restore` (restore name is agent proposal) | Approved | 2026-12-15 | open-questions-answers.md (round 6) |
| IDENT-Q-066 | Timestamps for aggregate roots: `created_at`/`updated_at` added to User, Role, Permission aggregates (owner instruction). Audit events keep `occurred_at` as the single timestamp — no separate `created_at` (agent reading, awaiting confirmation) | Approved (audit part proposed) | 2026-12-15 | this turn |
| IDENT-Q-067 | `UserActivated` merged into `UserRegistered`: confirmation completion is activation; after successful registration the account is active. `UserActivated` dropped from the catalog | Approved | 2026-12-15 | this turn |
| SPEC-APPROVAL | IDENTITY-DM-001 (domain model) and IDENTITY-EV-001 (event catalogs) approved by owner; status set to approved | Approved | 2026-12-18 | specifications/identity/domain/ |
| IDENT-Q-068 | PostgreSQL enum types in storage: `personal_access_tokens.type` and `security_audit_events.actor_type` as native Postgres enums (owner instruction) | Approved | 2026-12-18 | this turn |
| SPEC-APPROVAL | IDENTITY-FS-004 (tokens and devices) approved by owner; status set to approved | Approved | 2026-12-18 | specifications/identity/feature/tokens-and-devices.md |
| SPEC-APPROVAL | IDENTITY-FS-003 (authentication) approved by owner; status set to approved | Approved | 2026-12-18 | specifications/identity/feature/authentication.md |
| SPEC-APPROVAL | IDENTITY-TC-002 (storage) approved by owner, including its labeled assumptions (soft-revocation columns on personal_access_tokens, dropped remember_token); status set to approved | Approved | 2026-12-18 | specifications/identity/technical/storage.md |
| IDENT-Q-069 | `identity.tokens.revoke_own` dropped from the permission catalog — revoking own tokens is authenticated-only self-service, no RBAC permission (supersedes the revoke_own part of Q-063; consistent with Q-034) | Approved | 2026-12-18 | this turn |

> Note: `docs/initialization/identity/decision-log.md` (DEC-001..DEC-004) is treated as a format example, not as recorded decisions — see IDENT-Q-028. DEC numbers start at DEC-001 for real proposals; the open items Q-029..Q-034 will become proposals when decided.
