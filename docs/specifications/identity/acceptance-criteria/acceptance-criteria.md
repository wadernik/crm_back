---
id: IDENTITY-AC-001
name: Identity acceptance criteria scenarios
version: 0.1.0
status: draft
updated_at: 2026-12-18
---

# Acceptance criteria

Each scenario is Given/When/Then against approved requirements. These become automated feature tests. Status `draft` — not verifiable until the governing specs are approved.

## Authentication

1. Given an active user with a valid PIN, when the user submits the PIN, then authentication succeeds and an access token is issued (audit: UserLoginSucceeded, AccessTokenIssued).
2. Given an active user, when an invalid PIN is submitted, then authentication fails and no token is issued (UserLoginFailed, reason invalid_pin).
3. Given a PIN that matches no user, when submitted, then authentication fails (UserLoginFailed, reason unknown_user, `user_id` null in audit).
4. Given 5 wrong PIN attempts from one client within 1 minute, when a 6th PIN attempt arrives, then the PIN path for that client is rejected for 2 minutes (429; UserLoginFailed, reason account_locked).
5. Given the PIN path is disabled for a client, when the same client submits correct email+password, then the fallback path succeeds (separate bucket, Q-053).
6. Given 5 wrong email+password attempts from one client within 1 minute, when a 6th arrives, then the email+password path is rejected for 2 minutes.
7. Given a locked-out client, when it authenticates successfully on the other path, then the counters for the successful path reset (Q-016).
8. Given a client under lockout, when its previously issued token is used, then it still works (Q-018).
9. Given a draft user, when any authentication attempt occurs, then it fails (reason account_inactive, Q-009).
10. Given a blocked user, when authenticating via PIN or fallback, then both fail (reason account_inactive, Q-013).

## Tokens & devices

11. Given a successful login, when the same device (same IP+UA fingerprint) logs in again while its token is valid, then the old token is invalidated and replaced by a new one (AccessTokenRevoked, reason replaced_by_new_token).
12. Given a user with one token, when that user logs out, then only that token is revoked and the device is considered disconnected (Q-024).
13. Given a user with several tokens across devices, when the user revokes all, then all tokens except the one used for the request are revoked, and no other user's tokens are touched (Q-002/Q-034).
14. Given an `employee_access` token issued 2 hours ago, when used, then it is expired and the request gets 401 (Q-023/Q-038).
15. Given a token issued for a user, when the user's role permissions change, then the token's stored abilities snapshot does not change, but application permission checks use the new state via the cache rule (Q-005/DEC-002).

## Registration & lifecycle

16. Given an admin/manager creates a draft user, when the draft is saved, then UserCreated is recorded and the confirmation link is sent automatically with 3-day TTL (Q-008).
17. Given a confirmation link, when opened repeatedly, then it remains readable, and when confirmation is completed once, any second confirmation attempt is rejected (Q-008).
18. Given an expired link (3 days), when used, then it is rejected (Q-008).
19. Given an active link, when an admin/manager resends it (optionally to another email), then a new token is generated, the old link is deactivated, and the account email is changed (Q-048/Q-054; audit UserEmailChanged).
20. Given a non-admin user, when attempting resend, then it is denied (Q-048).
21. Given the confirmation flow, when the user edits details, sets a valid password, then the system generates a 6-digit PIN respecting all format rules and the denylist, shows it once, emails it, and sets `activated_at` (Q-010/Q-031/Q-044/Q-045/Q-046).
22. Given a password not meeting the rules (length, digit, special set), when set, then it is rejected (Q-022).
23. Given a blocked user, when blocked, then all existing tokens are revoked (Q-013); when unblocked by admin/manager, audit records UserUnblocked with the actor (Q-013).
24. Given a draft user, when a block is attempted, then it is rejected (Q-036); when soft-deleted, then it is deleted (Q-036).
25. Given a soft-deleted user, when restored, then the user is usable again; audit history was preserved throughout (Q-014).

## RBAC

26. Given a role without a permission, when a user of that role calls the operation, then access is denied (default-deny, Q-050).
27. Given an Administrator, when calling any permission-gated operation, then access is granted regardless of assignments (Q-050).
28. Given a permission registered without assignment, when any role user calls it, then access is denied; registration does not auto-grant (Q-050).
29. Given exactly one role per user, when the role changes, then audit records old_role_id/new_role_id with the actor (Q-026/Q-050).
30. Given self-service keys (`identity.profile.*`), when any authenticated user of any seeded role uses them, then access is granted (Q-063). Revoking own tokens requires no permission key — authenticated only (Q-034, IDENT-Q-069).
31. Given a role-permission assignment change, then the next authorization check for an affected user reflects the change (cache invalidation via role version key, DEC-002).
32. Given a user not holding `identity.roles.assign_permissions` (and not Administrator), when attempting to change role permissions, then it is denied (Q-050).

## PIN management

33. Given an authenticated user in profile settings, when triggering `forget PIN`, then the system generates a new PIN, shows it once, sends it to the email, and revokes the user's existing tokens (Q-044/Q-041; audit UserPinChanged, change_method self_service).
34. Given an admin/manager triggers regeneration for another user, then the new PIN is delivered to that user via email only and the triggering admin/manager cannot see it; tokens revoked (Q-055/Q-041; audit UserPinReset).
35. Given a password or PIN change, then all existing tokens of the user are revoked (Q-041).

## Audit & integrity

36. Given audit rows, when ordinary application code attempts update or delete, then it is not permitted (append-only, Q-026).
37. Given events older than 12 months, when the daily maintenance command runs, then they are deleted (Q-026/Q-042).
38. Given a system-initiated action, then audit records `actor_type = 'system'` with `actor_user_id` NULL (DEC-001).
39. Given any audit event, then no submitted PIN or raw account identifier appears in stored data (Q-026).
40. Given a failed login for an unknown user, then the attempt is recorded with `user_id` null (Q-026).
