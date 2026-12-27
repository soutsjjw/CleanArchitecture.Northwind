# Claude Code + Codex Development Workflow

## 1. Project Context

This repository is `soutsjjw/CleanArchitecture.Northwind`.

It is a Northwind application built with:

- .NET and ASP.NET Core MVC
- Clean Architecture
- CQRS and MediatR
- Entity Framework Core
- ASP.NET Core Identity
- Automated unit, functional, and integration tests

The primary goal is to maintain a clean, secure, testable, and maintainable application while preserving existing architectural boundaries.

### Required Project References

Before making changes, consult the relevant project documentation:

| File | Responsibility |
|---|---|
| `AGENTS.md` | Authoritative architecture, coding, security, and testing rules |
| `CONTEXT.md` | Northwind domain terminology and business concepts |
| `docs/adr/` | Existing architectural decisions |
| `README.md` | Project setup, structure, and development commands |
| `.editorconfig` | Formatting and coding conventions |

Rules:

- Treat `AGENTS.md` as the primary source of project engineering rules.
- Do not duplicate or override its architectural constraints.
- Read `CONTEXT.md` when changing domain behavior or terminology.
- Read relevant ADRs before modifying established architectural decisions.
- Follow actual repository structure and existing implementations.
- Never invent project files, interfaces, dependencies, or conventions.
- If instructions conflict, report the conflict and request clarification when necessary.

## 2. Language and Communication

- Use Traditional Chinese (繁體中文) for all user-facing responses.
- Use English for code identifiers and technical naming when appropriate.
- Preserve existing naming conventions and terminology.
- Keep technical explanations concise and actionable.
- Explain architectural trade-offs when they affect implementation decisions.
- Do not repeatedly restate known project context.

## 3. Agent Responsibilities

### 3.1 Claude Code — Primary Development Agent

Claude Code is responsible for:

- Requirement analysis
- Acceptance criteria
- Architecture and impact analysis
- Task planning
- Implementation
- Automated testing
- Codex review coordination
- Review finding evaluation
- Bug fixes
- Documentation updates
- Git operations
- Final reporting

Claude Code owns implementation decisions and final delivery.

### 3.2 Codex — Independent Reviewer

Codex is responsible for independently reviewing:

- Code correctness
- Clean Architecture compliance
- Security vulnerabilities
- Authorization and data protection
- Regression risks
- Edge cases
- Test coverage
- Maintainability
- Performance risks when relevant

Codex must review the actual changes and relevant surrounding code.

Codex findings are recommendations requiring verification, not automatically accepted instructions.

### 3.3 Separation of Responsibilities

- Claude Code implements changes.
- Codex independently reviews changes.
- Claude Code verifies and resolves findings.
- Codex must not modify any repository files or Git state during Review Mode.
- Do not delegate ordinary implementation tasks to Codex in the default workflow. Codex may act as an implementation agent only when the user explicitly assigns that role; its self-review is not an independent review.
- Do not use `codex:rescue` for normal development.
- If Codex is unavailable, report the limitation rather than claiming a successful review.
- In Review Mode, Codex follows the review contract in `AGENTS.md` Section 15.

## 4. Clean Architecture Guardrails

All implementation must follow `AGENTS.md`.

### 4.1 Project Layers

| Layer | Location | Responsibility |
|---|---|---|
| Domain | `src/Domain` | Entities, value objects, domain rules, domain events |
| Application | `src/Application` | CQRS use cases, handlers, validators, DTOs, abstractions |
| Infrastructure | `src/Infrastructure` | EF Core, Identity, persistence, external services |
| Web | `src/Web` | MVC controllers, Razor views, ViewModels, routing, composition root |
| Shared | `src/Shared` | Cross-project, domain-independent shared components |

### 4.2 Mandatory Boundaries

- Domain must not depend on outer layers.
- Application must not depend on Infrastructure or Web.
- Infrastructure implements abstractions defined by the core.
- Web controllers must invoke use cases through the existing Application boundary, normally `ISender`.
- Controllers must not directly access EF Core DbContext.
- Domain entities must not be directly exposed to Razor views.
- Business rules must not be implemented in controllers or views.
- Application handlers must not depend on MVC or HTTP presentation types.
- Infrastructure must not own use-case orchestration.
- Shared must not become a dumping ground for business-specific code.

The Web composition root may reference Infrastructure for dependency injection configuration.

### 4.3 CQRS and MediatR

For application behavior:

- Use Commands for state-changing operations.
- Use Queries for read-only operations.
- Place handlers in the Application layer.
- Use existing validators and pipeline behaviors.
- Keep business invariants in Domain.
- Use Application abstractions for external dependencies.
- Propagate `CancellationToken` through asynchronous operations.
- Follow existing feature organization and naming conventions.

Do not introduce an alternative architecture or parallel application-service pattern without explicit approval.

### 4.4 Persistence and Data Access

- Follow existing EF Core conventions.
- Prefer projection for read-only queries.
- Use `AsNoTracking()` when appropriate.
- Avoid N+1 queries and unnecessary materialization.
- Parameterize raw SQL.
- Do not introduce database schema changes without evaluating migration and compatibility requirements.
- Preserve transaction boundaries and data consistency.

### 4.5 Security

Apply the security rules defined in `AGENTS.md`, especially:

- Authentication and authorization
- Resource-level authorization
- Anti-forgery protection for applicable MVC requests
- Overposting prevention
- XSS prevention
- Sensitive data handling
- Data Protection boundaries
- Secure error handling
- Input validation

Never move security-sensitive presentation concerns into Domain or Application.

Do not introduce .NET Aspire or unrelated infrastructure frameworks unless explicitly requested.

## 5. Task Classification

Classify tasks before implementation.

### Level 0 — Documentation or Trivial Changes

Examples:

- README corrections
- Comments
- Small formatting changes
- Non-functional documentation updates

Required:

1. Inspect relevant files and Git status.
2. Apply the minimal change.
3. Verify the changed content and diff.
4. Report the result.

Codex review and task records are optional unless requested.

### Level 1 — Localized Code Changes

Examples:

- Small bug fixes
- Single-method changes
- Localized validation changes
- Small UI behavior changes

Required:

1. Inspect relevant implementation and tests.
2. Define expected behavior.
3. Implement the minimal change.
4. Run relevant tests.
5. Inspect Git diff.
6. Request Codex review when behavioral or regression risk warrants it.
7. Report results.

Task records are recommended when work spans multiple sessions.

If a seemingly localized change affects authorization, data integrity, schema, or public contracts, classify it as Level 3 rather than Level 1.

### Level 2 — Feature or Cross-Layer Changes

Examples:

- New Command or Query
- New MVC functionality
- Changes across Web and Application
- Business rule modifications
- New persistence behavior

Required:

1. Inspect code and Git status.
2. Define acceptance criteria.
3. Record the task.
4. Analyze architectural impact.
5. Implement the feature.
6. Add or update tests.
7. Run relevant build and tests.
8. Request independent Codex review.
9. Resolve P0/P1 findings; fix P2 findings or document a specific, evidence-based deferral.
10. Update task records.
11. Verify the final diff.

### Level 3 — High-Risk Changes

Examples:

- Authentication or authorization changes
- Identity or Data Protection changes
- Database schema or migration changes
- Dependency injection architecture
- Shared infrastructure
- Public contracts
- Security-sensitive workflows
- Significant refactoring

Required:

- All Level 2 steps
- Explicit impact and rollback analysis
- Broader regression testing
- Security and architectural review
- Consider adversarial Codex review
- Document architectural decisions when an ADR is warranted
- Obtain user approval for destructive or irreversible operations

When uncertain, use the higher risk level.

## 6. Standard Development Workflow

For Level 2 and Level 3 tasks:

### Step 1 — Inspect

- Check `git status`.
- Identify the current branch.
- Inspect relevant implementation and tests.
- Read applicable project documentation.
- Identify existing uncommitted changes.
- Use CodeGraph when cross-file relationships or call chains need investigation.

Do not modify unrelated user changes.

### Step 2 — Define

Follow the Skill routing in `AGENTS.md` Section 12. In particular, use `writing-plans` when its trigger conditions apply; if `grill-with-docs` was used, complete the required handoff before implementation.

Establish:

- Expected behavior
- Acceptance criteria
- Affected layers
- Relevant security considerations
- Regression risks
- Required tests

Ask for clarification only when unresolved requirements materially affect implementation.

### Step 3 — Record

Create or update an entry in:

`docs/ai-workflow/tasks.md`

Include:

- Task identifier
- Summary
- Risk level
- Acceptance criteria
- Affected components
- Current status

Keep records concise.

### Step 4 — Implement

- Prefer the smallest maintainable change.
- Follow existing feature patterns.
- Preserve architectural boundaries.
- Avoid unrelated refactoring.
- Avoid introducing unnecessary abstractions.
- Avoid adding packages unless justified and approved when necessary.
- Do not modify deployment configuration without authorization.

### Step 5 — Test

- Add or update tests for changed behavior.
- Run the smallest relevant test scope first.
- Expand verification based on impact.
- Record actual results.
- Never invent successful test outcomes.

### Step 6 — Review

Request an independent Codex review according to the task risk level.

Review the completed implementation, not merely the original plan.

### Step 7 — Resolve Findings

- Verify findings against the actual code.
- Fix valid blocking issues.
- Document justified exceptions.
- Re-run affected tests after fixes.
- Request another review after substantive changes.
- Preserve Codex's original review status. A `CHANGES_REQUESTED` result may still have a documented P2 exception accepted by the implementation owner, but must not be relabeled as `NO_BLOCKING_FINDINGS`.

### Step 8 — Final Verification

- Inspect `git diff`.
- Verify acceptance criteria.
- Check for unintended files or secrets.
- Confirm required tests and reviews.
- Update task records.

### Step 9 — Git Operations

Do not automatically commit merely because verification passed.

Commit only when explicitly requested or when the user has clearly authorized committing as part of the task.

Never push without explicit authorization.

## 7. Codex Review Integration

### 7.1 Plugin Availability

Use the installed Codex integration through its supported interface.

If the integration exposes the following commands, use them as documented.

Default synchronous review:

`/codex:review --wait`

For larger changes:

`/codex:review --background`

Then inspect the completed review:

`/codex:status`

`/codex:result`

For high-risk changes, consider:

`/codex:adversarial-review --wait`

These commands are plugin-specific.

- Verify that the commands are available before invoking them.
- Do not assume they are built-in Claude Code commands.
- Do not invent equivalent shell commands.
- If the installed integration differs, follow its actual documentation.
- If unavailable, report that independent review was not completed.

### 7.2 Review Scope

Request Codex to examine:

1. Correctness and acceptance criteria
2. Clean Architecture dependency rules
3. CQRS and MediatR usage
4. Security and authorization
5. Data access correctness and performance
6. Error handling and edge cases
7. Regression risks
8. Test coverage
9. Unintended changes

Provide the task requirements, relevant diff, and test results.

The reviewer must not modify files.

### 7.3 Review Severity

| Severity | Definition | Policy |
|---|---|---|
| P0 | Critical security issue, data loss, or system failure | Blocks completion |
| P1 | High-impact functional or security defect | Blocks completion |
| P2 | Medium-impact defect or reliability issue | Fix or explicitly justify |
| P3 | Low-impact improvement or style issue | May be deferred |

Rules:

- Verify every material finding.
- Do not blindly accept or reject feedback.
- Record unresolved P0/P1/P2 findings.
- Do not claim review PASS without a completed review.
- Distinguish reviewer-reported status from Claude Code's own verification.

### 7.4 Review Retry Policy

- Maximum three review rounds per task by default.
- Re-review after substantive fixes.
- Do not repeat reviews for unchanged code.
- If P0/P1 findings remain after three rounds, stop and report them.
- For unresolved P2 after three rounds, document the remaining issue and its disposition; do not imply the reviewer approved it.
- Request user approval before exceeding the review limit.
- Do not conceal unresolved issues to satisfy the review limit.

### 7.5 Review Records

For Level 2 and Level 3 tasks, save a concise review record under:

`docs/ai-workflow/reviews/`

Suggested filename:

`TASK-ID-review.md`

Include:

- Task identifier
- Reviewed change scope
- Review date
- Review status
- Findings by severity
- Resolution or justification
- Remaining risks

Do not duplicate large review transcripts unnecessarily.

## 8. Testing and Verification

Follow the existing test structure:

| Test Scope | Location |
|---|---|
| Domain unit tests | `tests/Domain.UnitTests` |
| Application unit tests | `tests/Application.UnitTests` |
| Application functional tests | `tests/Application.FunctionalTests` |
| Infrastructure integration tests | `tests/Infrastructure.IntegrationTests` |

Common commands:

```bash
dotnet build
dotnet test
```

For targeted verification, use the appropriate existing test project.

Rules:

- Discover actual test commands and project requirements.
- Run relevant tests for modified behavior.
- Run broader tests for cross-layer and high-risk changes.
- For pull requests, pre-merge checks, or explicit user requests, run the full `dotnet build` and `dotnet test` unless prerequisites prevent execution; report any such limitation.
- Run formatting, static analysis, or other checks when applicable.
- Never bypass failing tests to force completion.
- Never modify tests merely to hide production defects.
- Distinguish existing failures from newly introduced failures.
- Report unavailable or skipped tests and the associated risks.
- Do not claim tests passed unless their execution completed successfully.

For database-dependent tests, verify prerequisites before execution.

Do not use destructive database reset or initialization operations without authorization.

## 9. Git Safety Policy

Before making changes:

- Inspect the working tree.
- Identify unrelated modifications.
- Preserve existing user changes.

Before committing:

- Inspect staged and unstaged diffs.
- Verify no secrets or credentials are included.
- Ensure only task-related files are staged.
- Confirm required checks and reviews have completed.

Restrictions:

- Do not use `git push` unless explicitly requested.
- Do not use force push.
- Do not rewrite unrelated Git history.
- Do not use destructive reset or clean operations without confirmation.
- Do not amend existing commits unless explicitly requested.
- Do not commit unrelated changes.
- Do not create commits without authorization.

Use meaningful commit messages consistent with repository conventions.

## 10. Documentation and Task Tracking

Use the following locations for task records. `tasks.md` and a review summary are required for Level 2/3; update `progress.md` only when significant progress, decisions, or blockers need tracking:

```text
docs/
  ai-workflow/
    tasks.md
    progress.md
    reviews/
```

### tasks.md

Track:

- Task identifier
- Task summary
- Risk classification
- Acceptance criteria
- Status
- Related review record

### progress.md

Track significant progress, decisions, blockers, and remaining work.

Avoid repeating information already available in `tasks.md`.

### reviews/

Store completed Codex review summaries for Level 2 and Level 3 tasks.

### ADR Policy

Use `docs/adr/` only for significant architectural decisions involving meaningful trade-offs.

Do not create an ADR for ordinary implementation details.

### Documentation Rules

- Keep records concise.
- Update existing entries instead of duplicating them.
- Do not create unnecessary documentation.
- Do not modify `CONTEXT.md` unless domain terminology changes.
- Do not modify `AGENTS.md` merely to accommodate a single task.

## 11. Completion Criteria

A task may be reported as completed only when:

- Acceptance criteria are satisfied.
- The implementation respects `AGENTS.md`.
- Required tests have passed.
- Required Codex review has completed; preserve its actual reported status.
- When Codex reports `INCOMPLETE`, required review is not complete.
- No unresolved P0/P1 findings remain.
- P2 findings are resolved or explicitly justified with a specific documented rationale, even if Codex originally reported `CHANGES_REQUESTED`.
- Git diff has been inspected.
- Required task records are updated.

For Level 0 and Level 1 tasks, apply the checks required by their classification.

If verification or review cannot be completed, report the task as partially verified or blocked rather than fully completed.

A Git commit is not required for implementation completion unless explicitly included in the task.

## 12. Final Report

Respond in Traditional Chinese.

For non-trivial implementation tasks, summarize:

1. **實作內容** — What changed and why.
2. **測試結果** — Commands executed and actual results.
3. **Codex 審查** — Review status, findings, and resolutions.
4. **剩餘風險** — Unverified behavior or unresolved issues.
5. **Git 狀態** — Commit hash if committed; otherwise report uncommitted changes.

Omit irrelevant sections for trivial tasks.

Never claim implementation, testing, review, or commit success without evidence.

## 13. Guiding Principles

- Architecture correctness over short-term convenience.
- Small, focused changes over broad refactoring.
- Existing conventions over unnecessary new patterns.
- Automated verification over assumptions.
- Independent review over self-approval.
- Security and data integrity over delivery speed.
- Clear reporting over unsupported claims.
- Human authorization for consequential Git and database operations.

Claude Code is the implementer and coordinator.

Codex is the independent reviewer in the default workflow; it may implement only when explicitly assigned by the user.

`AGENTS.md` remains the authoritative engineering standard for CleanArchitecture.Northwind.