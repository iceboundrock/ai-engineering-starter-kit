# 02 — Clean-Room Oracle Generation

## Inputs

- Signed-off spec path: `{{ORACLE_SPEC_PATH}}`
- Public interface schema/contract path: `{{INTERFACE_SCHEMA_PATH}}`
- Oracle output directory (e.g. `tests/oracle/<feature>/`): `{{ORACLE_OUTPUT_DIR}}`
- Test command (optional; detect from repo configuration if omitted): `{{TEST_COMMAND}}`

## Task

Run in a **fresh session**. Read only `{{ORACLE_SPEC_PATH}}` and `{{INTERFACE_SCHEMA_PATH}}` and generate an executable, black-box testing oracle under `{{ORACLE_OUTPUT_DIR}}` covering every invariant (`INV-xxx`) and confirmed boundary scenario in the spec.

## Hard Constraints

1. **Clean-room isolation:** Never read, reference, or import internal business implementation modules or private data structures (e.g., private modules under `src/`). Observe behavior solely through public interfaces, real sandbox processes, or external persistent state.
2. **No mocking core logic:** Controlled stubs/fakes are allowed only for uncontrollable external third-party network services (e.g., payment gateways, public APIs). Never mock core business logic, database transactions, or authentication/authorization flows.
3. **No fragile waits or swallowed errors:** Never use fixed `sleep()` calls to wait for async state (use bounded polling or explicit event barriers). Never swallow exceptions with broad `try/catch` or `try/except`, and never weaken or skip assertions to force a pass.
4. **Deterministic reproducibility:** Every randomized or property-based test must print a replayable `<seed>`. Every failing assertion must include:
   - the target `<INV-xxx>` identifier;
   - the minimal failing input or operation sequence;
   - expected state vs. actual state;
   - a single-line `<repro-command>` to rerun the check.
5. **Pre-patch Fail verification:** Run the generated oracle against the current unimplemented or buggy baseline using `{{TEST_COMMAND}}` (or the repository's test runner). Confirm every new check fails because the target feature is missing or violates the invariant, not because of syntax, import, or environment errors. Only report checks you actually executed, and attach the observed failure log summary.
6. **Stop points:** Stop and ask the human if:
   - `{{ORACLE_SPEC_PATH}}` or `{{INTERFACE_SCHEMA_PATH}}` has an ambiguity that changes pass/fail semantics;
   - any newly generated check unexpectedly passes during `Pre-patch Fail` verification;
   - environment blockers prevent executing the oracle suite.

## Deliverables

1. Executable oracle tests under `{{ORACLE_OUTPUT_DIR}}`, organized by verification layer (`L1`, `L2`, `L3`, plus `L4`/`L5` artifacts if required by the spec).
2. A **Coverage Mapping Table** mapping each `INV-xxx` and confirmed boundary scenario in `{{ORACLE_SPEC_PATH}}` to the exact test function(s) guarding it. Mark any item that cannot be automated as `UNVERIFIED_GAP` with an explicit reason; never pad coverage with placeholder tests.
3. The observed **Pre-patch Fail** command and failure log excerpt confirming each check fails for the intended invariant reason.
