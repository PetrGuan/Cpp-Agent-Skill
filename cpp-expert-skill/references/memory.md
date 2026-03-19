# C++ Memory Management & Ownership

## The Ownership Rule

Every heap-allocated object must have **exactly one clear owner** at all times. Ownership is expressed through types, not comments.

## Smart Pointer Selection

| Pointer Type | Ownership | Use When |
|-------------|-----------|----------|
| `std::unique_ptr<T>` | Exclusive | Default choice. Single owner; transfer via `std::move` |
| `std::shared_ptr<T>` | Shared | Multiple owners with shared lifetime. Use sparingly. |
| `RefPtr<T>` (custom) | Shared, COM-style | Object implements `IRefCounted` interface |
| Raw pointer (`T*`) | **Non-owning** | Observer/borrowed reference; never manages lifetime |

### std::unique_ptr -- Default Choice

```cpp
auto spTask = std::make_unique<LoadTask>(type, handle);
queue.Push(std::move(spTask));  // Transfer ownership
```

### Raw Pointers -- Non-Owning Only

```cpp
void OnChanged(IHost* pHost, const INode* pNode) const;  // Borrowed

class Reactor {
    DataStore* m_pStore;   // Non-owning -- lifetime managed externally
};
```

## RAII -- Everything

### Scope Guards
```cpp
auto guard = GetScopeGuard([]() { Cleanup(); });

BasicScopeGuard SetContextForScope(const Data& data) noexcept
{
    Data old = GetContext();
    SetContext(data);
    return BasicScopeGuard([old]() { SetContext(old); });
}
```

### Locks -- Always RAII
```cpp
// Good: RAII
{ std::lock_guard<std::mutex> lock(m_mutex); m_map.emplace(k, std::move(v)); }

// Bad: NEVER manual lock/unlock
m_mutex.lock(); DoWork(); m_mutex.unlock();
```

## Move Semantics

```cpp
queue.Push(std::move(task));                        // Transfer ownership
[data = std::move(m_pending)]() mutable { ... };    // Move into capture

template <typename T>
void Dispatch(const wchar_t* name, T&& func) {
    auto item = MakeItem(name, std::forward<T>(func));  // Perfect forward
    AddToQueue(std::move(item));
}
```

## Key Rules

1. **Default to `unique_ptr`** -- only `shared_ptr` when sharing is required.
2. **Raw pointers are non-owning** -- they borrow, never manage lifetime.
3. **RAII for everything** -- locks, handles, state restoration, cleanup.
4. **Use `sp` prefix** for smart pointers, `p` for raw pointer parameters.
5. **Transfer with `std::move`** -- never copy a `unique_ptr`.
6. **Scope guards for paired operations** -- set/restore, open/close, push/pop.
