## Language and idioms

C++20. Headers `.hpp`, implementation `.cpp`. `snake_case` throughout — types,
functions, variables, namespaces — matching the standard library, so project
types read like `std::` types (Core Guidelines NL.10). `UPPER_CASE` for macros
only; template parameters `CamelCase`.

### C++20 facilities this project expects

- **Concepts over SFINAE.** A constrained template uses `requires` or a named
  concept. New `enable_if`/tag-dispatch in a C++20 codebase is a finding.
- **Ranges** where they replace an iterator-pair call, and views where they avoid
  materialising an intermediate container. Not as a reflex — a plain loop that is
  clearer stays.
- **`<span>`** instead of pointer+length, **`string_view`** for non-owning string
  parameters.
- **`<=>`** for ordered types rather than hand-writing six comparisons.
- **Designated initializers** for aggregate construction.
- **`constexpr`/`consteval`/`constinit`** where the value is known at compile
  time.
- `std::format` only if the toolchain's library actually ships it; otherwise say
  what the project uses instead. Modules are not assumed.

### Correctness

- **`[[nodiscard]]`** on every function whose return value is the point: factories,
  getters, anything returning a status or `optional`. Ignoring such a return is a
  bug, and this is how the compiler says so.
- **Ownership is explicit.** `unique_ptr` by default, `shared_ptr` only where
  ownership is genuinely shared, raw pointers and references as non-owning
  observers. A bare `new`/`delete` needs a reason in the PR.
- **Rule of zero.** A type declaring any of destructor, copy or move declares all
  five or inherits them — check whenever a type gains a member.
- **`const` by default** on parameters, methods and locals.
- Pass by value for sinks, `const&` for observers. Never return a reference or
  view into something that dies at the end of the call.
- Container invalidation is checked at every mutation inside a loop.
- No undefined behaviour excused as "works on our compiler": signed overflow,
  strict-aliasing violations, reading an uninitialised value, out-of-lifetime
  access.

### To decide per project

<Error handling: exceptions, error codes, or an `expected`-like type — note that
`std::expected` is C++23, so a C++20 project needs its own or a third-party one.
Exceptions on or off. RTTI on or off. The build's warning level and whether
warnings are errors. Delete the rest of this section once filled in — this file
is yours once copied.>
