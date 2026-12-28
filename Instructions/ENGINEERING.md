# Engineering guidelines

## Skill selection

| Task | Skill |
| --- | --- |
| Requested discovery interview before planning | `plan-prompt-grill` |
| Broad iOS quality review across multiple components | `ios-review-and-quality-improvements` |
| Debugging Codex itself in codex-rs, including CLI, TUI and app server | `codex-debugging` |

## Feature Development Workflow

### Before Writing Code

1. **Clarify requirements** — Restate the goal. Ask questions if ambiguous.
2. **Identify failure modes** — Identify what can go wrong:
   - Invalid inputs
   - Missing dependencies
   - Network/IO failures
   - Concurrency issues
   - Memory Leaks / Resource exhaustion
3. **Classify work by priority**:
   - **A. Core flow**: Happy path + direct error cases
   - **B. Edge cases**: Unusual but valid scenarios
   - **C. Out of scope**: Document, don't implement
4. **Check existing code** — Is this already solved? Can you extend rather than create?

### Implementation Order

1. Write failing test for core happy path
2. Implement minimum code to pass
3. Write failing tests for core error cases
4. Implement error handling
5. Refactor if needed (tests stay green)
6. Add edge case tests only after core is solid

### Before Submitting

- [ ] All tests pass
- [ ] No commented-out code
- [ ] No TODO without context (`// TODO: [reason] description`)
- [ ] New Swift types, properties, and functions include Xcode documentation comments
- [ ] Error messages are actionable
- [ ] No secrets, credentials, or hardcoded environment-specific values
- [ ] Formatting/linting passes

---

## Debugging Process

### When Something Fails

1. **Reproduce reliably** — Can you trigger it consistently?
2. **Isolate the scope** — What's the smallest input that fails?
3. **Read the error** — Actually read it. Full stack trace.
4. **Form a hypothesis** — One specific guess about the cause
5. **Test the hypothesis** — Add logging, write a test, or inspect state
6. **Fix and verify** — Change one thing. Confirm it's fixed.
7. **Add regression test** — Ensure it can't silently break again

### Don't

- Change multiple things at once
- Assume you know the cause without evidence
- Delete error handling to "simplify"
- Fix symptoms instead of root causes

---

## Code Organization

### File Structure

- One type per file
- Filename matches type name exactly
- Group by feature/domain, not by layer
- Shared utilities in `Core/` or `Common/` — zero domain dependencies

### Dependency Direction

```
Features → Services → Core
    ↓          ↓        ↓
   UI      Business   Utilities
           Logic
```

- `Core/` depends on nothing internal
- `Services/` depends only on `Core/`
- `Features/` depends on `Services/` and `Core/`
- No circular dependencies
- Features are deletable without breaking unrelated code

---

## Error Handling

### Rules

1. Define domain-specific error types per module
2. Include context: what failed, with what inputs
3. Map external errors at boundaries — don't leak implementation details
4. Fail at the source — don't pass invalid state hoping someone handles it
5. Errors are API — design them like success paths

### Error Checklist

- [ ] Message helps diagnose the problem
- [ ] Includes relevant context (IDs, paths, values)
- [ ] Caller can distinguish error types programmatically
- [ ] Transient vs permanent failures are distinguishable

---

## Refactoring

### When to Refactor

- Before adding a feature (make the change easy, then make the easy change)
- After tests pass (not during implementation)
- When you touch code that's hard to understand

### When NOT to Refactor

- While debugging
- Without test coverage
- Unrelated to the current task
- "While I'm here" changes — make a separate commit or ticket

### How to Refactor

1. Ensure tests exist and pass
2. Make one structural change
3. Run tests
4. Repeat

Never change behavior and structure in the same step.

---

## Dependencies

### Before Adding

1. Can we solve this in <100 lines ourselves?
2. Is it actively maintained?
3. What's the transitive dependency cost?
4. What's the license?
5. What if it disappears tomorrow?

### Rules

- Wrap third-party APIs behind interfaces you control
- Pin versions explicitly
- Isolate imports to wrapper modules
- Update deliberately, not automatically
