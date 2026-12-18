---
id: IDENTITY-FS-002
name: Registration and activation
version: 0.1.0
status: draft
updated_at: 2026-12-15
---

# Functional spec: Registration

## Flow (approved)

1. An admin or manager creates a **draft account** for the user (IDENT-Q-006 round 1). A draft is a user without `activated_at` (IDENT-Q-009); it cannot be used in any way until activated.
2. The system automatically sends a **confirmation link** to the email on the draft (IDENT-Q-008).
3. The user opens the link and, on the confirmation page: checks/edits personal details (name, phone; email) — then sets a password — then the system generates the PIN, shows it once on screen and sends it to the email, and the account becomes **activated** (`activated_at` set) (IDENT-Q-010/Q-044).
4. The PIN is system-generated, globally unique, and satisfies the format rules in `feature/authentication.md` (IDENT-Q-007/Q-031/Q-045).

## Confirmation link rules (approved, IDENT-Q-008/Q-048/Q-054)

- Openable an unlimited number of times; confirmation itself can be received only once.
- TTL: 3 days from creation.
- The token is stored hashed; the exact old link can never be re-derived or copied.
- Admin/manager may resend: a new link is generated, the old one is deactivated; they may specify another email address, which also **changes the account's email**.
- Resend is limited to admin/manager.

## Field rules (approved)

- `name` single column (first+last collapsed, IDENT-Q-037); `email` unique; `phone` optional, not unique, normalized (IDENT-Q-011); no `verified_at` — `activated_at` suffices (IDENT-Q-012).
- Self-edit of email during confirmation is allowed and audited via `UserEmailChanged` (IDENT-Q-061).

## Events

`UserCreated` at draft creation; `UserRegistered` at confirmation completion, which is also activation (IDENT-Q-067); `UserEmailChanged` on email change (IDENT-Q-027/Q-061). See `domain/events.md`.
