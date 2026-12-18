---
id: IDENTITY-FS-004
name: Tokens and devices
version: 0.1.0
status: approved
updated_at: 2026-12-18
---

# Functional spec: Tokens and devices

## Token types (approved, IDENT-Q-038)

| Type | Purpose | TTL policy | Status |
| --- | --- | --- | --- |
| `employee_access` | normal authenticated user access | 2 hours, fixed at issuance | specified |
| `integration_access` | trusted external systems / service-to-service | 1 week | reserved only — deferred to future iterations (IDENT-Q-049) |

Per-token-type TTL policy is configurable (IDENT-Q-023).

## Rules (approved)

1. Device = request fingerprint: IP + user-agent (+ platform + version) (IDENT-Q-001/Q-047). No device entity.
2. **One active token per device** (IDENT-Q-024). Re-authentication from the same device replaces the existing valid token; the previous token is invalidated (IDENT-Q-033).
3. Logout revokes only the token used for the request; the device is then considered disconnected (IDENT-Q-024).
4. Any authenticated user may revoke **all their own** tokens **except the one in use** — no permission required, self only (IDENT-Q-002/Q-034).
5. Per-token abilities are the snapshot of the user's role permissions **at issue time** (IDENT-Q-005); application-level RBAC permission checks are separate and must not be replaced by token abilities (IDENT-Q-050).
6. All tokens are revoked when: the user is blocked (IDENT-Q-013), soft-deleted (IDENT-Q-014), or changes password/PIN including regeneration (IDENT-Q-041/Q-044).
7. Tokens for draft users are never issued (IDENT-Q-009).

## Events

`AccessTokenIssued`, `AccessTokenRevoked`, `UserLoggedOut` (IDENT-Q-026). Revocation reasons recorded: logout, replaced_by_new_token, revoke_all, block, deletion, credential_change.
