# AI-Assisted Testing Oracle Guide

When you use AI to generate a product's testing oracle, the main trap is circular reasoning and self-deception. If an agent reads the implementation code while writing verification, or uses mocks, weak assertions, and broad `try/catch` blocks to force a green build, the result is a fake oracle that always passes.

In this method, humans lock the product promises, AI enumerates edge cases and implements the checks, and clean-room isolation plus adversarial meta-verification test the oracle itself.

---

## 1. Five-Step Methodology (P-L-C-M-E)

### 1. Promise Extraction

Every oracle must anchor on user-visible business value rather than internal code structure. Humans first state the product's **promises** in domain terms: functional correctness, security boundaries, performance/cost red lines, and core experiences that must not regress. They also agree on which post-delivery signals count as success. Next, feed PRDs, interactive prototypes, public API contracts, and historical tickets to the AI, and have it act as an adversarial user and security auditor that breaks each promise into concrete invariants and the boundary or adversarial scenarios people tend to miss.

### 2. Layering

Do not turn every invariant into a brittle end-to-end test, and do not delegate everything to an LLM judge. Push each invariant down to the lowest-cost, highest-determinism verification layer:

| Priority | Verification Layer | Applicable Promise Types | Typical Artifacts |
| --- | --- | --- | --- |
| **L1 (Preferred)** | Static & structural constraints | Data schemas, module isolation, banned unsafe patterns | Schema validation, strict types, custom lint / dependency-graph rules |
| **L2 (Core)** | Black-box contract & property tests | Business logic, state transitions, idempotency, boundary values | Interface contract tests, property-based testing (random input sequences), differential tests |
| **L3 (Closed-loop)** | Runtime & metric probes | Real interaction flows, cross-service integration, performance & resource budgets | Isolated sandbox E2E, browser/client assertions, P99 latency & throughput thresholds |
| **L4 (High-risk core)** | Formal model checking | Distributed locks, concurrency races, crash recovery, financial ledgers | TLA+ state-machine specs and liveness/safety invariant proofs |
| **L5 (Last resort)** | Constrained semantic judge | Semantic drift and test-cheating patterns not exhaustively checkable statically | Read-only diff or output-evidence LLM-as-a-Judge scorecard |

### 3. Clean-Room Generation

Enforce **context isolation** and **permission isolation** when generating executable oracle code. The oracle generator may read only the Product Promise & Invariant Specification (`ORACLE_SPEC.md`) and public interface or protocol definitions; it **must not read business implementation source code** (or must run in a fresh session before implementation code exists) so it cannot fit assertions to buggy behavior. Store generated oracle files under a protected control-plane directory (`tests/oracle/<feature>/`) with deterministic path rules: implementation agents have read-only access to existing oracles and may not edit, delete, or silently skip them, while test-only changes may not touch production code.

### 4. Meta-Verification

Before accepting an AI-generated oracle into the repository as a gate, pass three mandatory checks:

- **Pre-patch Fail**: Run the new oracle against an unimplemented stub or buggy baseline. Every new check must fail deterministically for reasons matching the target invariant; an unexpected pass on old/stub code invalidates the oracle.
- **Mutation Kill**: Spin up an independent red-team session to inject 5–10 subtle defects into a reference implementation or sandbox copy (such as off-by-one bounds, skipped auth checks, swallowed exceptions, dropped concurrency locks, or hardcoded dummy returns) and verify the oracle kills them.
- **Anti-Cheat & Fragility Audit**: Scan the oracle code with static rules or a read-only diff judge to block mocks of core business logic under test, unconditional `try/except pass`, fixed long `sleep()` calls masking async races, and tautological assertions (such as comparing a function's output against itself).

### 5. Compounding Evolution

Whenever production monitoring or human code review catches a defect that slipped past the oracle, do not stop at adding a soft reminder to a prompt doc. Hand the defect context and minimal reproduction path to AI, and have it follow steps 3 and 4 to turn the defect into a permanent deterministic invariant in the oracle suite, so the same class of bug does not consume human attention again.

---

## 2. Workflow and Templates

Run the three templates in sequence across isolated sessions:

```text
01-spec ──► [human sign-off] ──► 02-generate ⇄ 03-audit ──► [human sign-off] ──► implementation
```

1. [01 — Product Promise and Invariant Specification](../prompts/oracle/01-spec.md): Draft `ORACLE_SPEC.md` from human-defined goals, success signals, and source docs, then stop for human sign-off.
2. [02 — Clean-Room Oracle Generation](../prompts/oracle/02-generate.md): Generate layered black-box checks under `tests/oracle/<feature>/` in a fresh session without reading implementation code, and verify `Pre-patch Fail`.
3. [03 — Red-Team Oracle Audit](../prompts/oracle/03-audit.md): Audit the generated oracle in an independent red-team session via cheat paths, mutation injection, and anti-pattern checks before locking it in.

---

## 3. 30-Second Human Sign-Off Checklist

Before locking an AI-generated oracle into the repository as a release gate, confirm four questions:

- **Do these guard promises I actually care about?** Every `INV-xxx` corresponds to a real user consequence rather than padded coverage numbers.
- **Did it genuinely fail on the old/stub baseline?** Confirm the `Pre-patch Fail` log failed on business-logic assertions rather than `ImportError` or environment setup issues.
- **Can a red team still cheat it easily?** Confirm critical cheat paths surfaced by the audit are closed with stricter assertions.
- **Will routine refactors break it?** Confirm assertions observe external state, output contracts, and core invariants rather than private method call counts.
