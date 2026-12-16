# IDENTITY-DEC-001: System actor representation in audit

Status: Accepted (Option A)

## Context

The `system` role was dropped as an assignable role (IDENT-Q-056), but actions initiated by the application itself must remain traceable. Audit events already have a nullable `actor_user_id` (IDENT-Q-052 decided "sentinel value in audit only").

## Question

How is a system-initiated audit event attributed?

## Options

### Option A: `actor_type` column

Add a `actor_type` column to `security_audit_events` with values `user` or `system`; `actor_user_id` stays NULL for system actions.

### Option B: Reserved sentinel identifier

Keep a fixed sentinel value in `actor_user_id` (e.g. a reserved UUID) with no corresponding user row.

## Recommendation

Option A.

## Consequences

- Explicit and queryable: one predicate (`actor_type = 'system'`) instead of remembering a magic id.
- No fake FK target; the nullable FK stays honest.
- Requires one additional column in the already-approved audit table — needs owner re-approval of the table shape.
- Option B would keep the approved column set unchanged but hides meaning in a magic value and complicates the FK/reference semantics.

## Approval

Approved by project owner, 2026-12-15 (open-questions-answers-005.md) — Option A.
