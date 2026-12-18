---
id: IDENTITY-FS-003
name: Authentication — PIN login, fallback, lockout
version: 0.1.0
status: approved
updated_at: 2026-12-18
---

# Functional spec: Authentication

## Rules (approved)

1. **PIN-only login**: a user authenticates with the numeric PIN alone; no other credential is required (IDENT-Q-015). The PIN is globally unique, so it identifies the user by lookup on the HMAC fingerprint (IDENTITY-DEC-001 mechanism, technical/pin-storage-and-lookup.md — see `technical/storage.md`).
2. **Fallback path**: email + password remains available as a fallback mechanism (IDENT-Q-007 round 1).
3. **Lockout is client-scoped only** — no user-scoped lockouts (IDENT-Q-015/Q-032). Client = IP + user-agent (+ platform/version, IDENT-Q-047).
4. Attempt rules (IDENT-Q-016/Q-039/Q-053):
   - fixed window of 1 minute, separate counters per credential path, per client;
   - 5 wrong PIN attempts → PIN path for that client is disabled for 2 minutes;
   - 5 wrong email+password attempts → email+password path for that client is disabled for 2 minutes;
   - counters reset on a successful login (either path) or on TTL expiry;
   - the disable applies per client + credential-path bucket: locking the PIN path does not lock the email+password path;
   - lockout affects only new authentication attempts — already-issued tokens remain valid (IDENT-Q-018).
5. A failed attempt for an unknown user is recorded in audit with `user_id` null (IDENT-Q-026). The submitted PIN is never stored in audit events.
6. A successful PIN or fallback login issues/replaces the token for the client device per `feature/tokens-and-devices.md` (IDENT-Q-033).
7. Only activated users can authenticate; draft and blocked users cannot (IDENT-Q-009/Q-013).

## Password rules (approved, IDENT-Q-022)

- 8–32 characters, case-sensitive, at least one digit, at least one special character from `!@#$%^&*()_-+/\|`; same rules apply on change/reset. Hashing: Laravel default bcrypt (IDENT-Q-020).

## PIN format rules (approved, IDENT-Q-031/Q-045/Q-046)

- 6 decimal digits, leading zeroes allowed, no letters/symbols/whitespace;
- no ascending/descending sequential patterns, no all-identical digits, no simple repeated patterns (e.g. 121212);
- never from the denylist (`123123`, `321321` initially, config-based, developer-maintained).

## PIN presentation (approved, IDENT-Q-030/Q-044/Q-060)

- Shown once on screen and sent to the user's email in plaintext (accepted security risk); never re-viewable afterwards.

## Audit events

`UserLoginSucceeded`, `UserLoginFailed` (reasons: invalid_pin, account_inactive, account_locked, unknown_user) — catalog in `domain/events.md`.
