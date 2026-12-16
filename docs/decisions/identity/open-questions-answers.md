# Identity — Collected answers (consolidated)

Canonical answers file — all five answer rounds consolidated (originals approved for removal and deleted, 2026-12-15).

---

## Answers file: open-questions-answers.md

## Module boundary & domain model

- **IDENT-Q-001** — The device is simply a user-agent information taken from incoming request, combination of user-agent, platform and version.
- **IDENT-Q-002** — One device per one token only. `Revoke all tokens` means to revoke all current user's tokens excluding his currently using one. As for the role, let's create `user.revoke_all` permission for this.
- **IDENT-Q-003** — The frontend will be a separate hosted client, so it will use bearer tokens, and it should store it somewhere.
- **IDENT-Q-004** — It is dropped since we are using only Sanctum's personal access tokens exclusively, which means no Laravel session storage is required, personal access tokens are used for API auth.
- **IDENT-Q-005** — RBAC is modelled as data. We will have roles and permissions as entities. Each role can have several permissions. Each permission holds exact ability (e.g. `user.revoke_all`). Per-token abilities granted from roles at issue time. The list of roles: `admin`, `manager`, `sales`, `cashier`, `baker`, `confectioner`, `confectioner decorator`, `courier`, `system` (actions that would be performed by the application itself, not at assignable to user role).
- **IDENT-Q-006** — Yes, `admin` and `manager` from the registration flow are RBAC roles, and they are first-class roles in the role list (`manager` role will has fewer permissions).

## Registration flow

- **IDENT-Q-007** — Actually thinking about uniqueness for PIN-only lookups, the PINs should be system generated and they should be unique globally. And during account confirmation we should show the user already generated PIN number assigned to him instead of asking the user to enter the PIN. Also `IDENTITY-DEC-001.md` file was only the example of detailed proposal file structure, but good points are made there. The only difference though we still need to store credentials information (email and password) as a fallback mechanism to grant the user possibility to login via it if the PIN strategy failed.
- **IDENT-Q-008** — Registration link is sent automatically by system after draft creation, yes. About single-use, yes, I suppose the user should have the ability to open this link infinite amount of times, but confirmation should be recieved only once. TTL will be 3 days. We should be able to resend the new link to the user on demand (and deactivating the old one as well). Also I suggest to add the ability to copy the link so admin or manager could send it manually if something would happen to emails.
- **IDENT-Q-009** — I think we mark draft accounts just by not having `activated_at` filled in. Confirmed account will become activated with `activated_at` filled. Draft account cannot be used in any way until it was activated.
- **IDENT-Q-010** — User checks his personal information (name, phone) and edit them if needed on the same page. If everything is good, on the next step the user is prompted to fill in the password. Then system generates the PIN for user, shows it to him and activates his account.
- **IDENT-Q-011** — Phone is not unique and not a required field at all. It should be normalized. First name and last name could be stored stored and used simply as a `name`.
- **IDENT-Q-012** — Let's drop the `verified_at` at all since `activated_at` is already sufficient solution.
- **IDENT-Q-013** — Blocked user can't be used in any way at all. All existing tokens of blocked user should be revoked. Unblocking an admin and manager action with an audit event, yes.
- **IDENT-Q-014** — Same as with blocked user: all tokens should be revoked. Audit history should be kept of the soft deleted user. Deleted user can be restored.

## Authentication & lockout rules

- **IDENT-Q-015** — Let's redo a little lockout mechanism and make it simpler. We can identify the user by it's IP address and user-agent information for example. We can use that info to throttle attempts without identifying our exact user entity. In fact, we will not be identifying exact user to make per-user timeouts for now. PIN-only login does not require any other credential.
- **IDENT-Q-016** — 5 wrong PIN attempts, 5 wrong email+password attempts, the time window will be 1 minute, and the timeout duration will be 2 minutes. The counter resets on a successful login or after successful fallback login via email+password, also by TTL.
- **IDENT-Q-017** — After fallback, the PIN path is temporarily disabled for that user for 2 minutes until the timeout expires or after successful login.
- **IDENT-Q-018** — The lockout affect only new authentication attempts.
- **IDENT-Q-019** — Use Redis counters with TTL. Rate limiter backend with Redis. As `IDENT-Q-015` stated, we will not use users in lockout mechanism, so it's only the client scope bucket.
- **IDENT-Q-020** — Let's use Laravel's default bcrypt for now.
- **IDENT-Q-021** — Disregard this rule since the pins will be generated by the system.
- **IDENT-Q-022** — Max length - 32 symbols, case sensitive. Special charecter set: `!@#$%^&*()_-+/\|`. The same rule applies on password change/reset as well.

## Tokens & lifecycle

- **IDENT-Q-023** — Token TTL: 2 hours; fixed expiration at issuance with configurable policies per token type.
- **IDENT-Q-024** — Single-token logout revokes only the token used for the request; the *current* device then considered disconnected, it can't hold several tokens. One token per one device.

## Events & contracts

- **IDENT-Q-025** — Use option A.
- **IDENT-Q-026** — Table name: `security_audit_events`. Use an append-only table: the application may insert events, but ordinary application flows must not update or delete existing records. Retention cleanup should run through a dedicated maintenance process. Columns:
| Column | Type / purpose |
| --- | --- |
| id | UUID or ULID primary key |
| event_type | Stable event identifier, e.g. UserLoginSucceeded |
| occurred_at | Timestamp when the event occurred |
| user_id | Nullable FK/reference to the affected user |
| actor_user_id | Nullable ID of the user who initiated the action, if different |
| ip_address | IP address, preferably using PostgreSQL inet |
| user_agent | Raw or normalized user-agent string, with a length limit |
| token_id | Nullable reference to the issued/revoked token |
| metadata | JSONB for event-specific, non-sensitive attributes |

Minimum event catalog:
| UserLoginSucceeded | Successful PIN authentication | auth_method, token_id if a token was issued |
| --- | --- | --- |
| UserLoginFailed | Failed PIN authentication | reason: invalid_pin, account_inactive, account_locked, unknown_user |
| UserLoggedOut | Explicit logout, when the client reports it | token_id, logout_method |
| AccessTokenIssued | New access token created | token_id, token_type, expires_at |
| AccessTokenRevoked | Token revoked | token_id, revocation_reason |
| UserCreated | User account created | target_user_id |
| UserActivated | Account activated | target_user_id |
| UserDeactivated | Account deactivated | target_user_id, reason if provided |
| UserPinChanged | User changes their own PIN | change_method: self_service or administrator |
| UserPinReset | Administrator resets another user's PIN | target_user_id |
| UserLocked | Account becomes locked | target_user_id, reason, locked_until if applicable |
| UserUnlocked | Account lock is removed | target_user_id |
| UserRoleChanged | User's role changes | old_role_id, new_role_id |
| UserPermissionChanged | User's permission changes | old_permissions, new_permissions |

A few decisions behind this catalog

Failed login attempts: record each attempt, including attempts for unknown users. Otherwise, you lose visibility into username/account enumeration and PIN guessing attempts. For unknown users, user_id remains null. Do not store the submitted PIN or the raw account identifier in the event.

Logout: record explicit logout when it is actually received. Do not assume that a client closing its browser or losing connectivity means the user logged out.

Role changes: record both the previous and new role. This is particularly important because role changes can grant or remove privileges. The actor should identify the administrator who made the change.

Retention policy: keep events for 12 months; automatically delete events older than the retention period; run cleanup periodically, for example once per day; restrict access to audit records to authorized administrators or security personnel (special permission which could be granted to the role); do not allow normal application users to modify or delete audit records.

- **IDENT-Q-027** — `UserCreated` emitted at draft creation and `UserRegistered` at confirmation completion. Use PascalCase naming.

## Governance

- **IDENT-Q-028** — As was stated before, `IDENTITY-DEC-001.md` is the format example.

---
## Answers file: open-questions-answers-002.md


## Open

### Blocking

- **IDENT-Q-029** — Alright, let's do an option A.
- **IDENT-Q-030** — The PIN is not re-viewable after activation. One-time display only.
- **IDENT-Q-031** — Let's add possibility to regenerate the PIN by the system. The format rules: 6 decimal digits (0-9); leading zeroes allowed; letters and symbols are not allowed; whitespace is not allowed; ascending or descending sequential patterns are not allowed; all identical digits are not allowed; simple repeated patters are not allowed (like 121212); commonly used PINs from a maintained denylist should not be generated.
- **IDENT-Q-032** — Let's leave lockout mechanism to client-scoped only, so identifying only by user agent fingerprint.
- **IDENT-Q-033** — If a client attempts to log in again from the same device, the existing valid token is replaced by a new one, and the previous token is invalidated.
- **IDENT-Q-034** — Drop the `user.revoke_all` permission, every logged-in user should be able to revoke all his devices, but only his. I don't have the full matrix yet. Each module probably will have basic set of permissions like `user.create`, `user.edit`, `user.get`, `role.create`, `role.edit`, `role.get`, `order.create`, `order.get`. Each new module can introduce specific permissions which I cannot describe right now. We probably should prepare the mechanism that will allow us to add new permissions and map them to the appropriate roles.

### Non-blocking

- **IDENT-Q-035** — Hmm, why should it be stored as plaintext. Confirmation link would be sent by email to the addressed user so we should be able to use the same link for manual copy. Clarify further what we will need here. Resend/copy is limited to admin/manager.
- **IDENT-Q-036** — A draft user cannot be blocked but can be soft deleted. The blocked user can be soft-deleted. Use the order as you introduced.
- **IDENT-Q-037** — Confirm, store the name in the single `name` column. Disregard information about separation of first and last name, the users will have just `name` field.
- **IDENT-Q-038** — I would define token types by the purpose and lifecycle of the credentials. In the beginning it would be 2 types:
    - `employee_access`: normal authenticated access to the application with short TTL policy (2 hours);
    - `integration_access`: access for trusted external systems or service-to-service integrations with long living TTL policy (1 week).
- **IDENT-Q-039** — Fixed window with separate counters per credential path.
- **IDENT-Q-040** — Yes. So we need to generate cryptographically random key and store it somewhere in .env files probably. What else do we need?
- **IDENT-Q-041** — Existing tokens should be revoked on password or PIN change.
- **IDENT-Q-042** — It could be the command which will run periodically (daily).
- **IDENT-Q-043** — Let's reserve special ID for the system.

---

## Answers file: open-questions-answers-003.md

- **IDENT-Q-044** — User in his profile settings can trigger it as `forget PIN` mechanism, the system will generate a new one for him. Admin or manager could be able to trigger the PIN regeneration for specific user and for themselves as well in their own profile settings. On the confirmation after registration process, the generated PIN is shown on screen and sent to the user's email. In the scenarios of regenerating new PIN, it is shown one time in screen and also sent to the corresponding email. The PIN regeneration revoke existing tokens like a change (this is a PIN change action so yes).
- **IDENT-Q-045** — True. The final answer is 6 digits.
- **IDENT-Q-047** — We use IP with user agent information as the fingerprint.
- **IDENT-Q-048** — Got you. We will now make the link copy-able. Can we store the confirmation token hashed and grant the admin or manager only the ability to resend the new email (with new token I assume), also with option to specify another email address? If it is possible, then go this way.
- **IDENT-Q-049** — I suggest to leave exact implementation in future iterations. But for now I can offer this: employee access and integraion access should be issued by different flows and probably identity models. For employee acceess tokens are associated with user's account and device. For integrations - the trusted systems will need their own identity and credentials system. Administrator provisions that identity and authorizes it to obtain tokens. For example, administrator creates an integration identity, identity module	validates integration credentials and issues/revokes tokens separately, external integration	authenticates using its assigned credentials. Those will be some special api routes. I don't have the full picture yet, we can just leave this token type for future implementations.

- **IDENT-Q-046** — PIN denylist initial contents: `123123`, `321321`. Store it as config. Maintenance is the developer's responsibility.
- **IDENT-Q-051** — Use proposed SHA-256 HMAC, hex-encoded fingerprint column with unique index. Propose the key for `.env` by yourself, trust you on this. Use per-environment separate keys, yes. Approve suggested rotation plan. I suggest to store the PIN fingerprint for fast lookups and PIN hash for verification. The fingerprint is deterministic: the same PIN and same secret key always produce the same fingerprint. The same pepper used for lookup only, bcrypt remains the verification hash. Confirm rotation policy.
- **IDENT-Q-052** — Lets choose the sentinel value in audit only.
- **IDENT-Q-053** — The 2-minute PIN-path disable apply per client+credential-path bucket, yes.

# Role-permission mechanism

**IDENT-Q-050** — Do not create the complete role to permissions matrix yet. We need to make the mechanism to add potential roles and permissions later (as a data, store them as DB-backed entities and their assignments). Do not attempt to invent or finalize permissions for modules whose functionality and authorization requirements have not yet been specified. The objective is to implement the RBAC infrastructure so that new roles and permissions can be introduced later without redesigning the authorization mechanism.

## Roles

Roles must be database-backed entities, not PHP enums or hardcoded authorization constants. The currently known roles are:
- Administrator
- Manager
- Cashier
- Baker
- Confectioner
- Confectioner-decorator
- Courier

These roles should be initially registered through database seeders.
Requirements:
- A user can have exactly one role at a time.
- Roles must be independently manageable as domain entities.
- The system must support adding new roles without modifying authorization infrastructure.
- Role identifiers must remain stable.
- Do not hardcode role names in business logic or authorization checks.
- Preserve the established rule that Administrator has unrestricted access throughout the application.

## Permissions

Permissions must be represented as database-backed records with stable, unique identifiers.
Each permission should contain, at minimum:
- Unique permission key.
- Human-readable name.
- Description.
- Owning module or bounded context.

Use a namespaced permission key convention: `<module>.<resource>.<action>`

Examples:

    identity.users.list
    identity.users.view
    identity.users.create
    identity.users.update
    identity.roles.list
    identity.roles.view
    identity.roles.create
    identity.roles.update
    identity.roles.assign_permissions

These examples represent currently known Identity functionality. They are not a complete permission catalog.

Requirements:
- Do not implement permissions for hypothetical or unspecified modules.
- Do not use PHP enums as the authoritative permission catalog.
- Do not hardcode the complete permission catalog in authorization logic.
- The architecture must allow individual bounded contexts to register their own permissions.
- Permission definitions should be introduced through application-controlled registration mechanisms, such as module-specific seeders or a permission registry.
- Registering a permission must not automatically grant it to any role.
- Adding a new permission must not require changes to the core RBAC infrastructure.

## Role-Permission Relationship

Implement a many-to-many relationship between roles and permissions.
A role can have multiple permissions, and a permission can be assigned to multiple roles.

Requirements:
- Role-permission assignments must be persisted in the database.
- Permissions can exist without being assigned to any role.
- The system must support adding and removing permission assignments without modifying PHP authorization code.
- Changes to role permissions must take effect according to a clearly defined authorization caching/invalidation strategy.
- Do not create a role-to-permission matrix for permissions whose requirements are unknown.

## Authorization Mechanism

Implement a centralized authorization mechanism. Application functionality must check permissions rather than directly comparing role names. For example, authorization should be expressed conceptually as: `user.hasPermission('identity.users.create')`

Avoid role-specific conditions such as: `user.role === 'Manager'`

Requirements:
- Default-deny behavior: an unassigned permission must not grant access.
- Administrator must retain unrestricted access according to the established project requirement.
- The authorization mechanism must work with permissions registered by future bounded contexts.
- Authorization checks must be consistent across HTTP endpoints, application use cases, and other relevant entry points.
- The Identity module owns the RBAC mechanism, while individual bounded contexts own the permissions required to execute their operations.
- Sanctum token abilities must not replace application-level RBAC permissions.

## Initial Identity Permissions

Implement only permissions for the currently specified user and role management functionality.
The known operations include:
User management

    List users.
    View an individual user.
    Create users.
    Edit users.
    Block user.
    Delete user.

Role management

    List roles.
    View an individual role.
    Create roles.
    Edit roles.
    Assign permissions to roles.
    Delete role.

Do not assume that delete operations are required unless explicitly specified.

Do not independently decide which non-administrator roles can execute these operations. Use only confirmed authorization rules. The Administrator's unrestricted access is already established and must not be treated as an unresolved question.

## Future Module Extensibility

The RBAC mechanism must support future bounded contexts introducing permissions independently.

For example, a future Orders module might register:

    orders.orders.create
    orders.orders.cancel
    orders.orders.change_status

A future Catalog module might register:

    catalog.products.create
    catalog.products.update
    catalog.products.list

These are illustrative examples only. Do not create these permissions now.

A future module must be able to:
- Define its permission identifiers and descriptions.
- Register those permissions in the shared permission catalog.
- Assign permissions to existing or newly created roles.
- Enforce those permissions in its own application functionality.

This must not require changes to the core Identity RBAC mechanism.

7. Security and Integrity
- Prevent duplicate permission identifiers.
- Prevent invalid role-permission assignments.
- Prevent unauthorized users from modifying role permissions.
- Avoid implicit permission grants.
- Ensure permission changes invalidate relevant authorization caches.
- Ensure that deleting or deactivating a role cannot leave users in an invalid authorization state.
- Preserve the Administrator access rule.
- Do not introduce wildcard permission grants as a substitute for the Administrator bypass unless there is an explicit architectural justification.

8. Expected Outcome

The result should provide:
- Database-backed roles.
- Database-backed permission catalog.
- Many-to-many role-permission assignments.
- Exactly one role per user.
- Centralized permission checking.
- Administrator unrestricted-access behavior.
- Initial permissions for confirmed Identity functionality only.
- An extensible permission registration mechanism for future bounded contexts.
- No speculative permissions or role assignments.
- Documentation of unresolved authorization requirements.

---

## Answers file: open-questions-answers-004.md

- **IDENT-Q-054** — It changes the user's email on the account as well.
- **IDENT-Q-055** — The PIN delivered to the target user only via email, and admin/manager cannot see it.
- **IDENT-Q-056** — `sales` role suppose to be `cashier sales`, `cashier` role already exists so `sales` could be disregarded. Confirming the final role list. `system` role could be also dropped. The `system` role refers to the execution of actions that the app initiates itself, this role is not assignable but could be somehow traceable. Need you suggestions.
- **IDENT-Q-057** — Confirm the permission `identity.users.unblock`.
- **IDENT-Q-058** — Self-service actions will get their own permissions as well.
- **IDENT-Q-059** — Waiting for the proposition, alright.
- **IDENT-Q-060** — PIN delivered by email as plaintext content, confirm, we do not need to mask it.

---

## Answers file: open-questions-answers-005.md

- **IDENT-Q-062** — Yes, redefine them as `UserBlocked` and `UserUnblocked`, the intentions was like it.
- **IDENT-Q-061** — Yes, add `UserEmailChanged` and cover user self-edit of email during confirmation.
- **IDENT-Q-063** — Yes, use exact keys (e.g. `identity.profile.view`, `identity.profile.edit`, `identity.profile.regenerate_pin`, `identity.tokens.revoke_own`) and yes seed to every role by default.

- **IDENT-Q-059** — Approved. Let's take an Option B. Yes, it's more complex, but more efficient on DB load.
- **IDENT-Q-056b** — Approved. Use option A.

- **IDENT-Q-064** — Drop UserDeactivated event. We don't deactivate users at all, only delete or block is acceptable.
- **IDENT-Q-065** — Yes, confirm.


