---
id: IDENTITY-FS-001
name: User management — lifecycle, block, deletion
version: 0.1.0
status: draft
updated_at: 2026-12-15
---

# Functional spec: User management

## Operations (approved permission set, IDENT-Q-050/Q-057)

List users, view a user, create users (draft), edit users, block user, unblock user (`identity.users.unblock` confirmed), delete user (soft), restore user (`identity.users.restore`), reset another user's PIN (`identity.users.pin_reset`). Which non-admin roles hold these permissions is **not decided** — only Administrator unrestricted access is established (IDENT-Q-050); the matrix remains open in `docs/decisions/identity/open-questions.md` (Q-050 contents).

## States (approved, IDENT-Q-009/Q-013/Q-014/Q-036)

- **Draft**: `activated_at` null; cannot authenticate or be used in any way.
- **Active**: `activated_at` set.
- **Blocked**: `blocked_at` set; the user cannot be used at all; **all existing tokens are revoked** at block. Unblocking is an admin/manager action, recorded in audit (`UserUnblocked`).
- **Deleted**: soft delete (`deleted_at`); all tokens revoked; audit history kept; the user can be restored.
- Precedence rules: a draft user **cannot be blocked** but can be soft-deleted; a blocked user can be soft-deleted; state order draft → active → (blocked ⇄ active), any state → deleted.

## Resolved during drafting (2026-12-15)

- Permission keys confirmed (IDENT-Q-065): `identity.users.pin_reset` (admin PIN reset for another user) and `identity.users.restore` (restore key name is the agent's proposal, as the answer confirmed the concept without naming it).
- `UserDeactivated` dropped from the audit catalog — only block and delete exist as actions (IDENT-Q-064); `UserBlocked`/`UserUnblocked` cover block.

## PIN management (approved, IDENT-Q-044/Q-055)

- Self-service `forget PIN` from profile settings regenerates the PIN: shown once + sent to the user's email; counts as a PIN change, so existing tokens are revoked (IDENT-Q-041).
- Admin/manager can trigger regeneration for a specific user or themselves; when triggered for another user the new PIN is delivered to the target user **via email only** — the triggering admin/manager cannot see it (IDENT-Q-055).
- On password or PIN change all existing tokens are revoked (IDENT-Q-041).

## Events

`UserCreated`, `UserRegistered` (confirmation = activation, IDENT-Q-067), `UserBlocked`, `UserUnblocked`, `UserPinChanged`, `UserPinReset`, `UserEmailChanged` (IDENT-Q-061/Q-062/Q-064). See `domain/events.md`.
