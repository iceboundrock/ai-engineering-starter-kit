# 03 — Red-Team Oracle Audit

## Inputs

- Signed-off spec path: `{{ORACLE_SPEC_PATH}}`
- Generated oracle directory: `{{ORACLE_DIR}}`
- Sandbox test command (optional; if omitted or execution is disallowed, perform static audit only): `{{SANDBOX_TEST_COMMAND}}`

## Task

Run in an **independent session** after oracle generation. Read `{{ORACLE_SPEC_PATH}}` and `{{ORACLE_DIR}}` to expose any false negatives (cheatable checks) or false positives (implementation-coupled or flaky checks) before locking the oracle into the repository.

## Operating Constraints

1. **Read-only toward the spec and oracle:** Never edit `{{ORACLE_SPEC_PATH}}` or weaken checks in `{{ORACLE_DIR}}` to make the audit pass.
2. **Sandbox hygiene:** If you inject mutations into a temporary sandbox copy to execute `{{SANDBOX_TEST_COMMAND}}`, revert or discard all temporary changes afterward and leave the working tree clean. Never touch production branches.
3. **Verification honesty:** Label every mutation result as `EXECUTED` (actually run via `{{SANDBOX_TEST_COMMAND}}` and observed) or `STATIC` (analyzed by inspection without execution). Never claim a mutation was killed in execution unless you ran it and observed the failure.

## Audit Steps

1. **Cheat Test:** Identify whether a lazy implementation that clearly violates business intent (e.g., hardcoded return values, omitted concurrency locks, skipped boundary checks, caught exceptions returning defaults) can still pass the oracle in `{{ORACLE_DIR}}`. List every viable cheat path.
2. **Mutation Injection:** Design at least 6 subtle mutations targeting core `INV-xxx` invariants (e.g., changing `>=` to `>`, removing an idempotency check, dropping a tenant filter, swallowing a parse error, inverting a retry condition). Evaluate whether `{{ORACLE_DIR}}` kills each mutation (by running `{{SANDBOX_TEST_COMMAND}}` if available, otherwise statically), and compute the Mutation Kill Rate (`<killed> / <total>`).
3. **Anti-Pattern Scan:** Inspect `{{ORACLE_DIR}}` for:
   - tautological assertions (always true, or verifying only mock behavior);
   - mocks of core business logic, database transactions, or auth flows;
   - fixed `sleep()` waits or broad exception-swallowing blocks;
   - over-coupling to internal implementation details that would break on valid refactors;
   - missing failure diagnostics (errors lacking `<INV-xxx>`, minimal input, expected vs. actual diff, `<seed>` for randomized tests, or `<repro-command>`).

## Output Format (Oracle Audit Report)

1. **Exploitable Cheat Paths** (ranked by severity) with concrete hardening fixes.
2. **Mutation Kill Matrix**: `Mutation | Target INV | Method (EXECUTED / STATIC) | Caught? | Fix if Survived`.
3. **Anti-Pattern Findings** with file path and line references.
4. **Final Verdict:** `PASS` (no critical cheat paths and 100% kill rate on core invariant mutations) or `REJECT` (with mandatory fixes). Stop after reporting; wait for human review before changing the spec or accepting the oracle.
