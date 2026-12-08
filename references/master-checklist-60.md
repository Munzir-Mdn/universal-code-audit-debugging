# Master checklist — 60 checkpoints
Record status, evidence, reason and phase for every checkpoint. PASS requires evidence; FAIL requires observed failure; NOT RUN means no adequate execution/inspection; N/A requires justification. A completed review is not necessarily a pass.

## Phase 1 — Understand
- [ ] C01 — Identify language and framework.
- [ ] C02 — Record runtime/compiler and versions.
- [ ] C03 — Define requirements and authorized scope.
- [ ] C04 — Record expected behavior.
- [ ] C05 — Record actual behavior and inputs.
- [ ] C06 — Inspect structure, manifests, lockfiles, instructions and Git status.

## Phase 2 — Diagnose
- [ ] C07 — Read full error message.
- [ ] C08 — Trace exception and call stack.
- [ ] C09 — Locate file, function and line.
- [ ] C10 — Classify syntax errors.
- [ ] C11 — Classify runtime errors.
- [ ] C12 — Classify logic errors.
- [ ] C13 — Prioritize first causally relevant error.

## Phase 3 — Inspect
- [ ] C14 — Parse or compile.
- [ ] C15 — Run configured lint.
- [ ] C16 — Analyze types and control flow statically.
- [ ] C17 — Review against requirements.
- [ ] C18 — Trace variables, loops and conditions.
- [ ] C19 — Check nulls, bounds, paths and libraries.
- [ ] C20 — Detect dead code including dynamic references.
- [ ] C21 — Detect meaningful duplication.

## Phase 4 — Reproduce and isolate
- [ ] C22 — Reproduce with same input and environment.
- [ ] C23 — Inspect sanitized logs or temporary print diagnostics.
- [ ] C24 — Use debugger and breakpoints.
- [ ] C25 — Compare actual and expected intermediate values.
- [ ] C26 — Bisect execution or known-good revisions safely.
- [ ] C27 — Establish root cause or label hypothesis.

## Phase 5 — Functional testing
- [ ] C28 — Unit tests.
- [ ] C29 — Integration tests.
- [ ] C30 — End-to-end tests.
- [ ] C31 — API contract and malformed input tests.
- [ ] C32 — Database constraints, transactions and migrations.
- [ ] C33 — Edge cases and boundary tests.
- [ ] C34 — Exception handling and cleanup tests.

## Phase 6 — Security audit
- [ ] C35 — Detect and redact hardcoded secrets.
- [ ] C36 — Scan dependencies against dated advisories.
- [ ] C37 — Check input validation and output encoding.
- [ ] C38 — Check authentication, authorization and sessions.
- [ ] C39 — Inspect SQL injection and XSS protections.
- [ ] C40 — Review privacy, storage and logging.
- [ ] C41 — Review permissions, TLS, CORS and deployment configuration.

## Phase 7 — Performance and architecture
- [ ] C42 — Measure latency and throughput.
- [ ] C43 — Check memory lifecycle and leaks.
- [ ] C44 — Review coupling, boundaries and failure modes.
- [ ] C45 — Inspect database query plans and indexes.
- [ ] C46 — Measure CPU, memory, I/O and connections.

## Phase 8 — Fix and refactor
- [ ] C47 — Propose minimal fix and verification plan.
- [ ] C48 — Obtain explicit scoped approval.
- [ ] C49 — Apply one logical change at a time.
- [ ] C50 — Refactor only if necessary and approved.
- [ ] C51 — Review diff and rerun targeted tests.

## Phase 9 — Verify
- [ ] C52 — Rerun original reproduction.
- [ ] C53 — Test normal, empty, invalid and extreme inputs.
- [ ] C54 — Run regression tests.
- [ ] C55 — Compare before and after results.
- [ ] C56 — Verify unaffected behavior and invariants.

## Phase 10 — Final report
- [ ] C57 — Review documentation against behavior.
- [ ] C58 — Verify reproducible build.
- [ ] C59 — Review deployment readiness and rollback.
- [ ] C60 — Report evidence, limitations and residual risks.
