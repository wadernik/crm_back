## Specification and Approval Workflow

### 1. General Principles

1. Treat approved specifications as the single source of truth for implementation.
2. Never treat assumptions, suggestions, or agent recommendations as approved requirements.
3. Never silently resolve ambiguous or conflicting business requirements.
4. Keep business requirements, domain decisions, architectural decisions, and implementation details clearly distinguished.
5. Every bounded context must maintain its own decision records under `docs/decisions/{module}/`.

### 2. Decision Management

Each bounded context must have the following directory structure:

```text
docs/decisions/{module}/
├── open-questions.md
├── decision-log.md
└── proposals/
```

**open-questions.md**

- Contains unresolved questions requiring clarification or a decision.
- Each question must have a unique identifier.
- Include relevant context and explain why the question matters.
- Where appropriate, provide possible options and their consequences.
- Identify whether the question blocks specification approval or implementation.
- Remove or mark questions as resolved once a decision has been made.

**proposals/**

- Contains individual decision proposals.
- Each proposal must include its context, problem statement, available options, recommended option, rationale, and consequences.
- Each proposal must have a unique identifier following the naming convention `{MODULE}-DEC-{NUMBER}`.
- Proposals must have an explicit status: `proposed`, `in_review`, `accepted`, `rejected`, or `superseded`.
- Proposals must not be considered authoritative until explicitly approved by the project owner.

**decision-log.md**

- Maintains a chronological record of decisions.
- Records accepted, rejected, and superseded decisions.
- Each entry must include the decision ID, summary, status, date, rationale, and reference to the corresponding proposal.
- Never delete historical decisions.

### 3. Approval Rules

1. Only the project owner can approve or reject requirements and decision proposals.
2. Agent may analyze, recommend, and prepare decisions, but must never approve its own proposals.
3. Explicit approval must be obtained before treating a proposed decision as authoritative.
4. Accepted decisions must be recorded in the corresponding module's decision log.
5. Approved requirements must be reflected in the relevant specification files.
6. Changes to previously approved requirements or decisions require a new review and explicit approval.
7. Previously approved decisions must not be silently overwritten.

### 4. Specification Development

1. Before creating or modifying a specification, inspect the relevant existing specifications, decisions, and open questions.
2. Identify missing information, ambiguities, contradictions, and unresolved dependencies.
3. Record unresolved questions in the corresponding module's `open-questions.md`.
4. Prepare decision proposals for significant domain, business, or architectural choices.
5. Distinguish blocking questions from non-blocking technical assumptions.
6. Do not present draft specifications as approved specifications.
7. Keep specifications focused on requirements and contracts rather than speculative implementation details.

### 5. Implementation Rules

1. Implement only against approved specifications.
2. Do not implement unresolved or unapproved business requirements.
3. Non-blocking implementation details may be decided by Agent when they do not alter approved requirements, domain rules, or architectural constraints.
4. Document significant technical assumptions and explain their rationale.
5. If implementation reveals a missing requirement, ambiguity, or conflict, stop the affected work and request clarification.
6. Never modify approved specifications without explicit authorization.
7. Keep implementation, automated tests, and approved specifications synchronized.

### 6. Cross-Module and Architectural Decisions

1. Decisions affecting a single bounded context must be recorded in that module's decision directory.
2. Decisions affecting multiple bounded contexts or the overall system must be documented in `docs/architecture/decisions/` using Architecture Decision Records (ADRs).
3. Module-specific decision proposals must reference relevant architectural decisions.
4. Never duplicate cross-cutting architectural decisions as independent module decisions without maintaining explicit references.

### 7. Specification Status

Use the following statuses consistently:

- `draft` — specification is being prepared, or has been prepared but was not yet handed to the project owner for review.
- `in_review` — the specification has been handed to the project owner for review, or the owner has requested changes; it remains `in_review` until explicitly approved.
- `approved` — specification has been explicitly approved.
- `implemented` — implementation has been completed and verified against acceptance criteria.
- `deprecated` — specification is no longer applicable.

Agent must never promote a specification to `approved` without explicit project owner approval.

Implementation completion alone does not justify the `implemented` status. Verification against approved acceptance criteria is required.

### 8. Specification Metadata

Each specification file must carry a metadata header with: `id`, `name`, `version`, `status`, `updated_at`.

- `updated_at` is the date of the last change to the file, including status transitions — approval is a change, so approving a specification must update `updated_at`.
- Post-approval content changes require a new review (§3.6) and must bump `version` and update `updated_at`.
- Status transitions (`draft` → `in_review` → `approved` → `implemented`) must be recorded in the module's `decision-log.md` with date and the approving decision reference, so approval history is auditable.
