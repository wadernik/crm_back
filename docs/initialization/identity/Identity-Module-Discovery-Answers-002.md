# Task: Identity Module Discovery

# Answers
## A. Module boundary
1. The model will handle those actions: User Management, Authentication, Token & Session Management, Device Management, RBAC & Authorization.
2. We can keep roles and abilities in the same context of Identity module.
## B. Sanctum usage model
3. I'm in between bearer api tokens and personal access tokens with growing tendency toward the use of personal access tokens. Currently for the first early implementation it would be frontend browser clients with multiple pages and with multiple devices support per account.
4. Expiration is required. And per token abilities in scope, yes. For revocation, we need both strategies: simple logout revoke single current token, and a separate special action or ability to revoke all tokens (unauth every device).
5. Sanctum will be the only guard.
## C. User lifecycle & data
6. The plan: an admin or manager creates a draft account for the user, after which a link to confirm registration is sent to the email address provided; the user then needs to set a password, verify their details, enter his personal PIN number and complete the registration confirmation. `email_verified_at` is a good idea, but we can use something simpler like `verified_at`.
7. Yes, we need the states. We can store `activated_at` and `blocked_at` as an activity or lockout metric. Use soft deletes. For the additional fields: first name, last name, phone, email.
8. It is a single-tenant only for now.
## D. Login & security rules
9. I want to make the PIN-based authentication: a user opens the login page, enters personal numeric PIN and successfully logs in without requiring credentials like email and password. The email+password is still a needed as a fallback mechanism after several wrong tries in short period of time. Rate-limiting will be a good thing there to throttle current attempts. If PIN was entered incorrectly several times, the user will be prompted to use email and password to authenticate. If that would be done incorrectly several times, we would apply the timeout then. If a user is identified during an authentication attempt (for instance, because the correct email address was provided), we can apply a timeout to any further login attempts for that user, even if they originate from a different network or device. Otherwise, we simply apply a timeout specific to the client being used for the login attempt (typically based on the IP address and client type). If these rules and instructions are not clear to you, clarify what you need to know.
10. For the basic password: 8 chars min, there should be at least one number and one special symbol like `%$#`. For the pin: 5 digits that cannot repeat consecutively more than twice if that rules is possible to implement, otherwise just simple 5 digits. Use argon2id for both password and pin.
11. MFA - out of scope. SSO - out of scope. OAuth - out of scope. None of those is needed in current implementation.
12. Yes, we can use audit for auth events. Simple DB logging would be enough.
## E. Runtime & contracts.
13. We should define them in specification, it does not exist yet. You can suggest a few possible options.
14. In general I would split the event into 3 separate catalogs: domain events, security audit events and integration events. For example, domain events could be: `UserRegistered`, `UserRoleChanged`, `UserPinChanged` and so on; for security audit: `UserLoginSucceeded`, `UserLoginFailed`, `AccessTokenIssued` and so on. As for integration events, it is to be done later. Initially I would not publish any of domain or security audit events into RabbitMQ until the moment some other module would need this, so for now only internal in-process.
15. Place all specifications into `specifications` folder inside `docs` in the corresponding module's folder. E.g. everything related to `Identity` will be in `identity` folder (`docs/specifications/identity`). Lowercase folder and file names. Every specification file should have the metadata: id, name, version, status (draft, in review, approved, implemented, deprecated) and date of update (updated_at).
The structure:
- in the root module folder place the specification file of the module and it's bounds;
- `feature` folder for all functional specifications;
- `domain` folder for domain model, aggregates, invariants, events and other DDD artefacts;
- `technical` for implementation contracts, how the functional requirements should integrate with the technical architecture;
- `acceptance-criteria` - how we can verify that the implementation sitisfies the requirements, basically the list of scenarios. E.g. for successfull authentication: `Given an active user with a valid PIN, when the user submits their PIN then authentication succeeds and an access token is issued`. E.g. for authentication with invalid PIN: `Given an active when the user submits an invalid PIN then authentication fails and no access token is issued`. These scenarios can later become automated feature tests.
16. Yes. I would explicitly introduce an approval workflow with a distinction between proposed decisions, unresolved questions, approved requirements, and implementation. Let's create a directory `decisions` alongside with `specifications` and put them there in corresponding module's folder (e.g. `docs/decisions/identity`). In `decision-log.md` file will be the records of approved and rejected decisions. Keep the concise historical record. In `open-questions.md` will be unresolved questions requiring clarification. In `proposals` directory will be the list of detailed proposals awaiting review (e.g. `docs/decisions/identity/proposals/IDENTITY-DEC-001.md`). Example of decision log file: `~/dev/crm_back_v3/docs/initialization/identity/decision-log.md`. Example of proposal file: `~/dev/crm_back_v3/docs/initialization/identity/IDENTITY-DEC-001.md`. More detailed information about approval workflow is located in  `~/dev/crm_back_v3/docs/ai/Specification and Approval Workflow.md`.

