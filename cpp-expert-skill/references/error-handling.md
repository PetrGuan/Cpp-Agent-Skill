# C++ Error Handling

## Error Strategy Hierarchy

| Mechanism | When to Use |
|-----------|------------|
| Crash assertions | Invariant violations = bugs. System is in broken state. |
| Exceptions | Recoverable failures at API boundaries -- I/O, network, bad input |
| `std::optional<T>` | Values that may legitimately be absent |
| `[[nodiscard]]` returns | Functions whose return value must not be ignored |

## Assertions

### Production Crash-Assertions
For conditions that **must** be true -- crash with diagnostics if violated:

```cpp
VerifyElseCrash(ptr != nullptr, DiagTag(0x1e291714));

VerifyElseCrash(Implies(allowedTargets > 0, pTarget != nullptr),
    DiagTag(0x1e3cc08b), { "id", id }, { "targets", count });

~Pool() noexcept { VerifyElseCrash(m_active == 0, DiagTag(0x1e1451c3)); }
```

### Debug Assertions
"Shouldn't happen, but we can survive":

```cpp
try { path = GetDirectory(); }
catch (const Exception&) { Assert(false, tag); }
return path;  // Empty on failure -- acceptable
```

## Exception Handling

### Catch-Log-Rethrow (Standard Boundary Pattern)
```cpp
try { ProcessTask(std::move(data)); }
catch (const AppException& ex) { Log(ex.Tag(), ex.Details()); throw; }
catch (const std::bad_alloc&) { throw; }  // Always rethrow OOM
catch (const std::exception& ex) { Log(ex.what()); throw; }
catch (...) { Log("unknown"); throw; }
```

### Anti-Patterns
```cpp
catch (...) { }                     // Bad: NEVER swallow silently
catch (std::exception ex) { }      // Bad: Slices! Use const ref
try { return c.at(k); } catch { }  // Bad: Don't use exceptions for control flow
```

## Error Path Design (Linus Philosophy)

Error paths should be **as clean as success paths**. Flat, not nested:

```cpp
// Bad -- deeply nested
if (auto c = Connect()) {
    if (auto s = c->Open()) {
        if (auto d = s->Read()) { return Transform(d); }}}

// Good -- early returns, flat
auto c = Connect();   if (!c) return Error("connect");
auto s = c->Open();   if (!s) return Error("open");
auto d = s->Read();   if (!d) return Error("read");
return Transform(d);
```

## Key Rules

1. **Crash-assert for invariants**, exceptions for recoverable, optional for absence.
2. **Include diagnostic tags** in every assert -- make crashes investigable.
3. **Catch by `const ref`**, in order of specificity.
4. **Always rethrow after logging** at boundaries.
5. **Error paths should be flat** -- early returns, not deep nesting.
6. **Don't guard impossible scenarios** -- trust control flow guarantees.
7. **Destructors: `noexcept`** with crash-asserts for cleanup validation.
