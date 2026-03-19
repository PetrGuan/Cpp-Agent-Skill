# C++ Design Patterns & Modern Idioms

## Architectural Patterns

### Command (Actor) Pattern
```cpp
void AddAttachment::Execute(IHost* pHost, const IHeader* pDraft, const Args* pArgs)
{
    if (!pDraft->IsDraft()) throw PreconditionViolated(...);
    auto id = AddAttachment(...);
    pHost->OnResultsAvailable(std::make_unique<Results>(id));
}
```

### Observer/Reactor Pattern
```cpp
class AccountReactor final : public ReactorBase {
    void OnObjectChanged(IHost* pHost, const INode* pNode) const override;
    void OnObjectDeleted(IHost* pHost, const INode* pNode) const override;
};
```
Reactors execute sequentially, not recursively.

### Batched Mutation (StoreModifier)
```cpp
{ StoreBuilder s; s.AddObject(&id).SetState(Error); }   // Build
{ StoreModifier s; s.GetObject(id).SetState(Normal); }   // Modify (atomic)
{ StoreInspector s; Assert(s.GetObject(id).IsNormal()); } // Inspect
```

### Factory Pattern
```cpp
RefPtr<IStorage> CreateStorage(bool snapshot = true);
std::unique_ptr<ITask> CreateTask(TaskType type, Args&& args);
```

## Modern C++ Features

### constexpr -- Compute at Compile Time
```cpp
constexpr uint16_t c_version = 2;
static constexpr std::array c_urls = { L"a.com"sv, L"b.com"sv };  // CTAD
static constexpr bool WantsResults = !std::is_same_v<TResults, void>;
constexpr TypedID() noexcept = default;
```

### if constexpr -- Compile-Time Branching
```cpp
if constexpr (!std::is_same_v<TResult, void>)
    m_result = std::static_pointer_cast<TResult>(std::move(value));
else
    UNREFERENCED_PARAMETER(value);
```

### std::optional
```cpp
bool IsAuth(const IAccount* p, const std::optional<AuthType>& t = std::nullopt);
```

### String Handling
- Parameters: `string_view` (non-owning)
- Return: `std::string` / `std::wstring` (owning)
- Storage: owned strings

### SFINAE / enable_if
```cpp
template <typename T>
struct Conv<T, std::enable_if_t<std::is_enum_v<T>>> {
    static auto Convert(T v) { return static_cast<std::underlying_type_t<T>>(v); }
};
```
**Prefer `if constexpr` over SFINAE** when possible.

### Iteration
```cpp
for (const auto& [key, value] : m_map) { ... }
auto it = std::find_if(r.begin(), r.end(), [id](auto& x) { return x.id == id; });

// Safe erase in loops
auto it = c.begin();
while (it != c.end()) {
    if (Remove(*it)) it = c.erase(it); else ++it;
}
```

### auto Usage
- Use for: Iterators, factory returns, lambdas, scope guards
- Avoid when: Explicit type adds clarity (`int count`, `bool valid`, `ObjectID target`)

## Key Rules

1. **`constexpr` for all compile-time values.**
2. **`if constexpr` over SFINAE** for simple branching.
3. **Pass strings by `string_view`**, return by owned string.
4. **`enum class` exclusively** -- never plain `enum`.
5. **Range-based for + algorithms** -- avoid raw index loops.
6. **`auto` when obvious**, explicit types when clarifying.
7. **Interfaces = `struct`** with `I` prefix, pure virtual methods.
8. **Factories return smart pointers.**
