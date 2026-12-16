---
id: IDENTITY-TC-003
name: Identity runtime strategies
version: 0.1.0
status: draft
updated_at: 2026-12-15
---

# Runtime strategies

## PIN lookup flow

1. Compute `fingerprint = hex(HMAC-SHA-256(pepper, submitted_pin))` — deterministic: same PIN + same key ⇒ same fingerprint (IDENT-Q-051).
2. Select user by unique `pin_fingerprint` (fast lookup).
3. Verify against `pin_hash` with bcrypt (Q-020/Q-051).
4. Rotation window: accept current **and previous** pepper keys during rotation (Q-051); rows written under the old key stay readable until rehashed.

## Lockout (approved: IDENT-Q-015/Q-016/Q-019/Q-039/Q-053)

- Redis, client-scoped only. Client key = hash of IP + user-agent (+ platform/version).
- Fixed 1-minute window; **separate counters per credential path** (pin | email_password).
- Counter key (proposed): `identity:lockout:{client_hash}:{path}` with TTL = window.
- Disable key (proposed): `identity:lockout:disable:{client_hash}:{path}`, TTL 2 minutes — while present, that path for that client is rejected (HTTP 429, RFC 7807).
- Counter resets on successful login on either path, or on TTL.
- Lockout affects only new attempts; issued tokens untouched (Q-018).

## RBAC authorization cache (approved Option B, IDENTITY-DEC-002)

- Redis cache keyed by user: `identity:perm:{user_id}` → permission set.
- Per-role version key: `identity:role_version:{role_id}`; bumped on any role-permission change; cache entries carry the role version and are recomputed when it mismatches.
- Administrator bypass evaluated without cache dependency (Q-050).

## Audit retention

- Daily scheduled maintenance command deleting events older than 12 months (Q-026/Q-042).
- Prerequisite flag: the skeleton has no default scheduler/worker container (README §9) — needs a scheduler decision when implemented; recorded, not decided.

## Queue / events

- Domain events are in-process only; no RabbitMQ publication until a consuming module exists (round 1, item 14).
