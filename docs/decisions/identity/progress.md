# Identity — Progress

Status: Phase 1 (discovery) complete — no open questions; awaiting project-owner approval to begin spec drafting. No code has been modified.

## Context for a new session

- Project: `~/dev/crm_back_v3` — Laravel 13 / PHP 8.5 modular monolith skeleton (PostgreSQL 18, Redis, RabbitMQ; Docker Compose, see README.md). Identity is the first module; `laravel/sanctum` is not yet installed — installation is an implementation-stage step, not part of the spec.
- Workflow rules: `docs/ai/Specification and Approval Workflow.md` — only the project owner approves; the agent must never self-approve; specs stay `draft` until approved; implement only against approved specs.
- Spec layout (when drafting starts): `docs/specifications/identity/` — module root file + `feature/`, `domain/`, `technical/`, `acceptance-criteria/`; lowercase names; metadata header per file (id, name, version, status, updated_at). Decision records live in `docs/decisions/identity/` (`open-questions.md`, `decision-log.md`, `proposals/`).
- Single hard constraint from the start: authentication uses Laravel Sanctum (bearer personal access tokens, the only guard).

## What was done

1. Probing questions asked (Phase 1 discovery).
2. Answers collected in five rounds, consolidated in `open-questions-answers.md` (canonical, approved).
3. Follow-up questions raised by answers were tracked as IDENT-Q-029…Q-063; all resolved — `open-questions.md` now holds the resolved record only.
4. Two proposals approved and recorded: IDENTITY-DEC-001 (audit `actor_type` column, Option A) and IDENTITY-DEC-002 (authorization caching, Option B — Redis user-keyed cache with per-role version-key invalidation; owner chose B over the agent's recommended A).
5. Decision log (`decision-log.md`) holds every approved decision with date and reference.

## Approved requirements digest (full wording in decision log / answers file)

- Scope: User Management, Authentication, Token & Session Management (tokens only, no session storage), Device Management, RBAC & Authorization in one bounded context.
- Auth: Sanctum PATs only guard; device = IP + user-agent + platform + version fingerprint, one token per device, same-device re-login replaces the token; token TTL 2 h (`employee_access`); `integration_access` type reserved for future iterations.
- PIN login: 6-digit system-generated globally unique PIN, hashed storage — HMAC-SHA-256 peppered fingerprint (lookup) + bcrypt (verification), pepper in `.env`; one-time display, shown on screen and sent plaintext by email; self-service `forget PIN` + admin/manager regeneration.
- Lockout: client-scoped only, Redis counters, fixed 1-minute window, 5 attempts per credential path, 2-minute disable, per client+path bucket; fallback path = email+password.
- Registration: admin/manager draft → auto email link (single confirmation, TTL 3 days, resend deactivates old, may change account email) → user verifies details, sets password, receives PIN → `activated_at`.
- States: draft (`activated_at` null), blocked (tokens revoked, unblock by admin/manager), soft delete (tokens revoked, restorable, audit kept).
- RBAC: DB-backed roles/permissions/assignments, one role per user, namespaced keys `<module>.<resource>.<action>`, default-deny, Administrator unrestricted, centralized permission checks, permission registration mechanism, self-service keys seeded to every role; final role list: Administrator, Manager, Cashier, Baker, Confectioner, Confectioner-decorator, Courier.
- Audit: append-only `security_audit_events`, event catalog including `UserBlocked`/`UserUnblocked`/`UserEmailChanged`, 12-month retention with daily cleanup command.
- API error envelope: RFC 7807 JSON.

## Next step

Draft `docs/specifications/identity/` files (module spec, feature, domain, technical, acceptance-criteria) as `draft` status — **blocked on project-owner approval** to begin.

## Files

```text
docs/decisions/identity/
├── progress.md                    (this file)
├── open-questions.md              (resolved record, none open)
├── open-questions-answers.md      (canonical consolidated answers)
├── decision-log.md                (chronological approved decisions)
└── proposals/
    ├── IDENTITY-DEC-001.md        (Accepted — Option A)
    └── IDENTITY-DEC-002.md        (Accepted — Option B)
```
