# S6: TDD — Test-Driven Development

> **Skill:** SK-S6-01 (TDD cycle)
> **Layer:** L1 | **Role:** Executor | **Trigger:** "test" / "TDD" / "用例" | **Budget:** ~1.5K

---

## Principle Bindings

| Principle | Enforcement |
|:---|:---|
| P4 Goal-Driven | Write tests FIRST, then implement (Red-Green-Refactor) |
| P1 Think Before Acting | Don't skip edge cases "because they won't happen" |
| P2 Simplicity First | Test behavior, not implementation details |

---

## Atomic Process

```
1. HAPPY    → ≥3 positive cases per endpoint/function
2. EXCEPTION→ ≥1 test per error type
3. EDGE     → null / empty string / max length / zero / negative / overflow
4. COVERAGE → Core paths ≥90%
```

### Three-Color Path

| Path | Color | Count | Scope |
|:---|:---|:---|:---|
| Happy | 🟢 Green | ≥3 per endpoint | Valid inputs, expected outputs |
| Exception | 🔴 Red | ≥1 per error type | Invalid inputs, error responses |
| Edge | 🟡 Yellow | ≥1 per boundary | null, empty, max, zero, negative |

---

## Output Template

```javascript
describe('Feature: {name}', () => {
  // Happy Path (🟢)
  test('should {expected} when {condition}', async () => { ... });
  test('should {expected} when {condition}', async () => { ... });
  test('should {expected} when {condition}', async () => { ... });

  // Exception Path (🔴)
  test('should return {error} when {invalid condition}', async () => { ... });
  test('should return {error} when {invalid condition}', async () => { ... });

  // Edge Case (🟡)
  test('should handle {edge} gracefully', async () => { ... });
  test('should handle {edge} gracefully', async () => { ... });
});
```

---

## Quality Gate

| Check | Target | Skill |
|:---|:---|:---|
| Core path coverage | ≥90% | SK-S6-01 |
| One assertion per test | Recommended | SK-S6-01 |
| All three paths covered | 100% | SK-S6-01 |
| Tests run in CI | 100% | SK-S6-01 |

---

## Anti-Patterns

| Anti-Pattern | Violates | Fix |
|:---|:---|:---|
| Tests that depend on execution order | P4 | Each test must be independent |
| Testing private methods instead of behavior | P2 | Test public interface only |
| 100% coverage goal on utility code | P2 | Focus on core paths ≥90% |
| Skipping edge cases | P1 | Edge cases are mandatory |

---

## Dependencies

→ **Next stage:** stages/S7-code.md (implement to make tests pass)
