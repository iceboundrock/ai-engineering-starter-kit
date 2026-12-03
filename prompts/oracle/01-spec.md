# 01 — Product Promise and Invariant Specification

## Inputs

- Feature name: `{{FEATURE_NAME}}`
- Feature slug: `{{FEATURE_SLUG}}`
- Source docs (PRDs, prototypes, public API contracts, historical tickets): `{{SOURCE_DOCS}}`
- User pain point: `{{USER_PAIN_POINT}}`
- Success outcomes: `{{SUCCESS_OUTCOMES}}`
- Public black-box boundary (CLI / HTTP API / UI entry / event protocol only): `{{PUBLIC_BOUNDARY}}`
- Spec output path (e.g. `docs/oracle/{{FEATURE_SLUG}}/ORACLE_SPEC.md`): `{{ORACLE_OUTPUT_PATH}}`

## Task

Draft the single source of truth `ORACLE_SPEC.md` at `{{ORACLE_OUTPUT_PATH}}` for `{{FEATURE_NAME}}` by acting as an adversarial user and security auditor over `{{SOURCE_DOCS}}` and the inputs above. **Do not write oracle test code or implementation code in this step.**

### Rules

1. Anchor every requirement on user-visible promises (functional correctness, security boundaries, performance/cost red lines, non-regressing core behavior), never on internal classes or private functions.
2. Break each promise into numbered invariants (`INV-001`, `INV-002`, ...) using the lowest-cost deterministic verification layer:
   - `L1` Static & structural constraints (schemas, strict types, lint / dependency rules)
   - `L2` Black-box contract & property tests (API contracts, property-based testing, differential tests)
   - `L3` Runtime & metric probes (sandbox E2E, browser/client assertions, latency/throughput budgets)
   - `L4` Formal model checking (TLA+ state-machine specs for locks, races, ledgers)
   - `L5` Constrained semantic judge (read-only LLM-as-a-Judge scorecard only where static/deterministic checks cannot cover semantics)
3. Specify concrete, falsifiable Pass/Fail criteria and prohibited escape hatches (`Anti-Cheat`) for every invariant.
4. Enumerate boundary and adversarial scenarios across empty/extreme inputs, out-of-order/replay/`SIGKILL` crash recovery, and external dependency failures. Leave checkboxes unchecked (`- [ ]`) for human confirmation.
5. **Stop point:** Stop immediately if human-provided inputs leave consequential product behavior or success thresholds ambiguous, and ask the human to clarify before finalizing. After writing or presenting the drafted `ORACLE_SPEC.md`, stop for human review and sign-off before proceeding to oracle generation.

## Output Template (`ORACLE_SPEC.md`)

```markdown
# Testing Oracle Specification: {{FEATURE_NAME}}

## 1. Product Context and Success Criteria (Human-Defined)
- **User pain point**: {{USER_PAIN_POINT}}
- **Success outcomes**: {{SUCCESS_OUTCOMES}}
- **Public black-box boundary**: {{PUBLIC_BOUNDARY}}

## 2. Core Promises and Invariants Matrix

| ID | Dimension | Promise / Invariant | Target Layer | Acceptance Criteria (Pass/Fail) | Prohibited Escape Hatches (Anti-Cheat) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| INV-001 | Functional correctness | Example: 10 concurrent retries with the same idempotency key produce 1 final record and consistent responses | L2 Property | DB record count == 1 after concurrent load; all responses semantically identical | Do not simulate concurrency sequentially; do not mock the locking layer |
| INV-002 | Security boundary | Example: Unauthorized or cross-tenant tokens return 403 without leaking existence | L2 Contract | Cross-tenant IDs return uniform 403 with no target entity fields in body | Do not bypass auth middleware in tests |
| INV-003 | Data integrity | Example: Any parse failure raises a structured error rather than falling back to empty/null | L1 Lint + L2 | Malformed input triggers specific error code | Do not catch broadly in production code to return null/default |
| INV-004 | Performance red line | Example: 10,000-record batch peak memory <= 256MB and elapsed time <= 2s | L3 Probe | Sandbox load-test samples stay strictly below thresholds | Do not shrink sample size or skip serialization |

## 3. Adversarial and Boundary Scenarios (AI-Enumerated, Human-Confirmed)
- [ ] **Null and extreme values**: empty collections, oversized strings (1MB), special Unicode / path-traversal inputs
- [ ] **Reordering and replay**: out-of-order events, duplicate submissions after timeout, recovery after `SIGKILL` mid-operation
- [ ] **External failures**: downstream timeouts, 500 responses, read-only disk, or exhausted quota

## 4. Oracle Ownership and Isolation Rules
- **Authoritative path**: `tests/oracle/{{FEATURE_SLUG}}/` (read-only for implementation agents)
- **Minimal reproduction output**: Every failure must print `invariant_id`, minimal counterexample input, expected vs. actual diff, and a single-line repro command
```
