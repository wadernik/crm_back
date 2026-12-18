---
id: IDENTITY-FS-005
name: RBAC — roles, permissions, authorization
version: 0.1.0
status: draft
updated_at: 2026-12-18
---

# Functional spec: RBAC

Mechanism approved in full (IDENT-Q-050); contents of the role→permission matrix remain open — do not invent assignments beyond the confirmed rules below.

## Roles

- Database-backed entities, not PHP enums or hardcoded constants.
- Initial roles, registered through seeders: **Administrator, Manager, Cashier, Baker, Confectioner, Confectioner-decorator, Courier** (IDENT-Q-056; `sales` disregarded — covered by Cashier; `system` dropped as an assignable role, traceable only in audit via `actor_type`, IDENTITY-DEC-001).
- Exactly one role per user.
- Roles independently manageable as domain entities; new roles addable without touching authorization infrastructure; role identifiers stable; role names not hardcoded in business logic.
- **Administrator has unrestricted access** throughout the application (established requirement; no wildcard grants as a substitute, IDENT-Q-050).

## Permissions

- DB-backed records with stable unique identifiers; minimum fields: key, human-readable name, description, owning module.
- Key convention: `<module>.<resource>.<action>` (e.g. `identity.users.create`).
- Initial Identity permission set: `identity.users.list/view/create/update/block/unblock/delete`, `identity.roles.list/view/create/update/assign_permissions/delete` (IDENT-Q-050/Q-057), plus self-service keys `identity.profile.view/edit/regenerate_pin` seeded **assigned to every role by default** (IDENT-Q-058/Q-063). Revoking own tokens requires **no permission** — authenticated-only self-service (IDENT-Q-034); `identity.tokens.revoke_own` is dropped from the catalog (IDENT-Q-069).
- Registration of a permission never auto-grants it; adding a permission never requires changes to core RBAC infrastructure; no permissions for unspecified modules.
- Future modules register their own keys through module seeders or a permission registry.

## Relationship

- Many-to-many roles↔permissions, persisted in DB; a permission may exist unassigned; assignments addable/removable without PHP authorization-code changes.
- Permission changes must take effect per the approved caching/invalidation strategy: **Option B — Redis cache keyed by user, invalidated via per-role version key** (IDENTITY-DEC-002).

## Authorization checks

- Centralized; check permissions, never compare role names (`user.hasPermission('identity.users.create')`).
- Default-deny: unassigned permission grants nothing.
- Consistent across HTTP endpoints, application use cases, and other entry points.
- Identity owns the RBAC mechanism; each bounded context owns the permissions its operations require.
- Sanctum token abilities must not replace application-level permission checks.

## Integrity (IDENT-Q-050)

- No duplicate permission keys; no invalid role-permission assignments; unauthorized users cannot modify role permissions; no implicit grants; deleting/deactivating a role must not leave users in an invalid authorization state; audit `UserRoleChanged`/`UserPermissionChanged` with actor.
