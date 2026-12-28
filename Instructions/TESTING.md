# Testing standards

## Skill selection

| Task | Skill |
| --- | --- |
| Write or review individual Swift Testing tests and assertions | `swift-testing-pro:swift-testing-pro` |
| Diagnose flaky tests, async waits, parallel execution or test plan issues | `swift-testing-expert` |
| Migrate XCTest or XCUIAutomation suites and modernize existing Swift Testing suites | `apple-xcode-skills:modernize-tests` |

## Testing

### Principles

- Tests are isolated: no shared state, no execution order dependencies
- One behavior per test, descriptive names: `test_build_failsWhenSchemeNotFound`
- Tests run in parallel — design for it
- Test behavior, not implementation
- Fast tests get run; slow tests get skipped

### Before Writing a Test

1. Check if the **behavior** is already tested (not just the code path — multiple tests can hit the same lines testing different behaviors)
2. Identify the mock in `Tests/Mocks/` — create only if missing
3. Identify the fixture in `Tests/Fixtures/` — create only if missing

### When Adding Features

1. **Document failure modes first** — List edge cases and failure scenarios in a comment block before writing implementation code:
   ```
   // Failure modes:
   // - Scheme not found in project
   // - Build timeout exceeded
   // - Simulator unavailable
   // - Concurrent build in progress
   ```
2. Write tests in this order:
   - Happy path for core flow
   - Error/failure cases for core flow
   - Edge cases (only after core flow is solid)
3. Don't skip ahead — core flow must be solid before edge cases

### Test Naming

```
test_{unit}_{condition}_{expectedResult}
```

Examples:
- `test_build_failsWhenSchemeNotFound`
- `test_parse_returnsNilForMalformedJSON`
- `test_cache_fetchesNewDataAfterExpiration`

### Structure: Arrange-Act-Assert

```
func test_example() {
    // Arrange — setup preconditions

    // Act — execute behavior under test

    // Assert — verify outcomes
}
```

One blank line between sections. No other structure.

### What to Test

| Test | Don't Test |
|------|------------|
| Public interface behavior | Private implementation details |
| Error handling paths | Framework/language behavior |
| State transitions | Trivial getters/setters |
| Business logic | Third-party library internals |

### Unit vs Integration

- **Unit**: Single component, mocked dependencies, fast
- **Integration**: Multiple components, real dependencies, slower

Default to unit tests. Use integration tests for:
- Critical paths that must work end-to-end
- Complex component interactions
- External service contract validation

---

## Mocks

**Location:** `Tests/Mocks/`

**Naming:** `Mock{ProtocolName}` (e.g., `MockBuildService`)

### Rules

1. One mock per protocol/interface
2. Mocks must be stateless or resettable between tests
3. Track all inputs received (for verification)
4. Allow stubbing return values (for control)
5. Provide `reset()` method to clear state

### Structure

```
MockBuildService
├── stubbedResult           // Control what it returns
├── receivedConfigurations  // Verify what it received
├── callCount               // Verify how many times called
└── reset()                 // Clear state between tests
```

### Don't

- Create test-specific mocks — reuse shared mocks
- Let mocks accumulate state across tests
- Mock what you don't own (wrap it first, mock the wrapper)

---

## Fixtures

**Location:** `Tests/Fixtures/`

- Static, deterministic test data
- Named descriptively: `validUser`, `expiredToken`, `malformedResponse`
- Minimal — only fields relevant to tests
- JSON/data files in `Fixtures/` folder
- Code-based fixtures in `{Type}+Fixtures` extension files
