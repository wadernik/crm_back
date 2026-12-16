---
id: IDENTITY-SPEC-001
name: Identity module — scope and boundaries
version: 0.1.0
status: draft
updated_at: 2026-12-15
---

# Identity module

Bounded context owning the lifecycle and access identity of users. All requirements below trace to approved decisions in `docs/decisions/identity/` (references are IDENT-Q-xxx / IDENTITY-DEC-xxx).

## Responsibilities (approved, IDENT-Q-001/Q-005)

1. **User management** — draft creation, edit, block/unblock, soft delete/restore (`feature/user-management.md`).
2. **Authentication** — PIN primary, email+password fallback, client-scoped lockout (`feature/authentication.md`).
3. **Token & session management** — Sanctum personal access tokens only; no Laravel session storage (IDENT-Q-004) (`feature/tokens-and-devices.md`).
4. **Device management** — device as a request fingerprint (IP + user-agent + platform + version), 1:1 with a token (IDENT-Q-001/Q-047) (`feature/tokens-and-devices.md`).
5. **RBAC & authorization** — DB-backed roles, permissions, assignments; this module owns the mechanism (IDENT-Q-005/Q-034/Q-050/Q-058) (`feature/rbac.md`).

## Out of scope

- MFA, SSO, OAuth (IDENT-Q-011, answers round 1).
- Session storage / session guard (IDENT-Q-004).
- The integration-identity model and `integration_access` tokens — reserved for future iterations, mechanism approved only in outline (IDENT-Q-038/Q-049).
- Permissions of other bounded contexts: each module registers its own permissions; Identity owns only its catalog and the mechanism (IDENT-Q-050).
- Email delivery infrastructure (assumption: existing mail infra delivers the links/PIN notices; delivery guarantees unspecified).

## Architecture constraints

- Laravel Sanctum, bearer personal access tokens, the only guard (project constraint; IDENT-Q-003/Q-004/Q-005).
- Frontend is a separately hosted client storing bearer tokens (IDENT-Q-003).
- Single-tenant (answers round 1).
- Infra: PostgreSQL, Redis (counters, lockouts, RBAC cache), append-only audit table; no RabbitMQ publication until another module requires it (IDENT-Q-014 round 1, Q-027).

## Layout

| Folder | Contents |
| --- | --- |
| `feature/` | functional specifications |
| `domain/` | aggregates, invariants, events, glossary |
| `technical/` | implementation contracts and runtime strategies |
| `acceptance-criteria/` | given/when/then scenarios, verifiable |

Status of every file: `draft` until explicit owner approval.
