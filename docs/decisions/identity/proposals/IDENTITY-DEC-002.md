# IDENTITY-DEC-002: Authorization caching / invalidation strategy

Status: Accepted (Option B — owner chose B over the recommended A)

## Context

IDENT-Q-050 requires that role-permission changes take effect "according to a clearly defined authorization caching/invalidation strategy".

## Question

Do we cache permission lookups, and how do changes become effective?

## Options

### Option A: No persistent cache; per-request memoization

Permissions are read from the DB per check and memoized for the duration of a single request. Invalidation is trivial: every new request sees the current state.

### Option B: Redis cache keyed by user

Permission lookups cached in Redis; invalidated by bumping a per-role version key on any role-permission change. Faster under high load; adds cache-coherency complexity (stale reads during multi-request windows, explicit invalidation paths).

## Recommendation

Option A for now. A CRM workload at this scale does not justify a permission cache; correctness is simpler. Upgrade to Option B only if measured load requires it.

## Consequences

- Role-permission changes are effective on the next request — no invalidation code, no stale window.
- One DB query per authorization check (memoized per request, so repeated checks in the same request cost nothing).
- `Cache::lock()`/Redis infra is untouched by this decision.

## Approval

Approved by project owner, 2026-12-15 (open-questions-answers-005.md) — Option B: Redis cache keyed by user, invalidated via per-role version key.
