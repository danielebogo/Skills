# Swift conventions

## Skill selection

| Task | Skill |
| --- | --- |
| General Swift implementation and data modeling | `write-swift` |
| API naming, argument labels and documentation review | `swift-api-design-guidelines-skill` |
| Actor isolation, Sendable, async tasks and Swift 6 migration | `swift-concurrency:swift-concurrency` |
| SwiftUI implementation and refactoring on iOS or macOS | `swiftui-expert:swiftui-expert-skill` |
| SwiftUI identity, environment and observation patterns across Apple platforms | `apple-xcode-skills:swiftui-specialist` |
| SwiftUI rendering bottlenecks and scrolling performance | `swiftui-performance-audit` |
| Adopting or reviewing Liquid Glass in SwiftUI | `swiftui-liquid-glass` |
| Focus navigation and restoration, especially on tvOS | `swift-focusengine-pro` |
| Core Data fetches, contexts, persistence and merge conflicts | `core-data-expert` |

## Code Style

### Naming

| Type | Convention |
|------|------------|
| Types/Classes | `UpperCamelCase` |
| Functions/Variables | `lowerCamelCase` |
| Constants | `lowerCamelCase` or `SCREAMING_SNAKE_CASE` (follow language convention) |
| Protocols/Interfaces | `UpperCamelCase`, noun or adjective |

---

### Documentation

Documentation is mandatory for every new Swift symbol that defines API or behavior:

- Types: `class`, `struct`, `enum`, `actor`, `protocol`, `extension` declarations that add public behavior, and type aliases.
- Properties: stored properties, computed properties, static properties, constants, bindings, and dependency references.
- Functions: instance functions, static functions, initializers, subscripts, protocol requirements, closures stored as properties, and factory helpers.

Use Xcode documentation comment format with triple-slash comments:

```swift
/// Coordinates playlist loading and queue updates for the player.
struct PlaylistCoordinator {
    /// The service used to resolve playlist metadata before playback starts.
    private let playlistService: PlaylistService

    /// Builds a play queue for the requested playlist.
    ///
    /// - Parameter playlistId: The stable identifier of the playlist to load.
    /// - Returns: A queue ordered according to the playlist metadata.
    /// - Throws: `PlaylistCoordinatorError.playlistNotFound` when no playlist exists for `playlistId`.
    func queue(
        for playlistId: String
    ) throws -> PlayQueue {
        // Implementation
    }
}
```

Documentation must explain intent, ownership, side effects, failure behavior, and non-obvious constraints. Do not write placeholder documentation that only repeats the symbol name. Keep docs concise, but make them useful in Xcode Quick Help.

---

### If and guard statement

- Prefer direct `if` checks for simple empty/non-empty conditions.

Preferred:
```swift
if array.isEmpty {
    return
}
```

Preferred:
```swift
if !array.isEmpty {
    // Use array
}
```

- Avoid `== true` / `== false` unless required (for example with optional chaining).

Preferred:
```swift
if viewModel.isReady {
    // Continue
}
```

Allowed when required:
```swift
if viewModel?.isReady == true {
    // Continue
}
```

- Avoid `guard` with double negation for simple early returns.

Preferred:
```swift
if string.isEmpty {
    return
}
```

Not preferred:
```swift
guard !string.isEmpty else {
    return
}
```

- Prefer multiline `guard` formatting for wrapped conditions and function calls, with `guard` and `else` on dedicated lines.

Preferred:
```swift
guard
    var playQueue = try queue(
        for: playlistHashId
    )
else {
    return false
}
```

Not preferred:
```swift
guard var playQueue = try queue(for: playlistHashId) else {
    return false
}
```

---

### Functions

- Do one thing
- Name describes what, not how
- Max 3-4 parameters — beyond that, use a config object
- Avoid boolean parameters — they obscure intent at call sites
- Prefer multiline function declaration and call formatting when parameters are present.

Preferred declaration:
```swift
func testFunction(
    a: Int,
    b: Int
) {
    //Implementation
}
```

Not preferred declaration:
```swift
func testFunction(a: Int, b: Int) {
    //Implementation
}
```

Preferred call:
```swift
testFunction(
    a: 0,
    b: 1
)
```

Not preferred call:
```swift
testFunction(a: 0, b: 1)

```

#### Trailing closure syntax

- Prefer Swift trailing-closure syntax lookups.

Preferred:
```swift
queue.channels.firstIndex { $0.primaryKey == channel.primaryKey }
```

Not preferred:
```swift
queue.channels.firstIndex(where: { $0.primaryKey == channel.primaryKey })
```

#### Multiline Formatting Rule

Use multiline formatting when:

- Parameters exceed one per line
- The declaration or call wraps due to length
- Readability benefits from vertical alignment

Avoid forcing multiline formatting for trivial single-parameter declarations or short calls that fit comfortably on one line.

The goal is consistency and readability, not mechanical formatting. Multiline style should improve clarity, reduce diff noise, and make parameter intent visually obvious.

##### Preferred (single short parameter, no wrapping)
```swift
func load(id: String)
```

##### Not Preferred (forced multiline for trivial case)
```swift
func load(
    id: String
)
```

##### Preferred (multiple parameters, improved alignment)
```swift
func configure(
    with playlist: Playlist,
    user: User,
    isPreview: Bool
) {
    // Implementation
}
```

##### Not Preferred (long horizontal line reducing readability)
```swift
func configure(with playlist: Playlist, user: User, isPreview: Bool) {
    // Implementation
}
```

##### Preferred call (wrapped for clarity)
```swift
configure(
    with: playlist,
    user: currentUser,
    isPreview: true
)
```

##### Not Preferred call (wrapped but not vertically aligned)
```swift
configure(with: playlist,
          user: currentUser,
          isPreview: true)
```

---

### Comments

- Explain WHY, not WHAT
- Delete comments that restate code
- TODO format: `// TODO: [context] description`
- Document non-obvious behavior and workarounds
