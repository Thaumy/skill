---
name: rust-code-style
description: Additional Rust code style choices for projects that already follow Rust's official style guide and API guidelines. Use when writing, reviewing, or refactoring Rust code to apply formatting, API, documentation, feature-gating, unsafe, macro, and testing preferences that are not covered by default rustfmt, Clippy, or the Rust Style Guide.
---

# Rust Code Style

Follow Rust's official guidance first: rustfmt defaults, the Rust Style Guide, the Rust API Guidelines, Clippy, and rustdoc conventions. This document records only choices where Rust leaves room for preference or where this style expects something more specific. Project-specific rules override this file.

## Formatting and imports

- Merge imports from the same module. Group standard library imports first, external crates next, and local crate imports last.
- Import the `Result` alias directly when the module has one clear error convention. Use `io::Result<T>` or a descriptive alias when it helps identify the error type.
- Use descriptive aliases for imports that share a name.
  ```rust
  use std::cmp::Ordering;
  use std::sync::atomic::Ordering as MemOrdering;
  ```
- Import types and traits directly when their names are clear. Qualify functions with their module when it helps identify their origin, as in `fs::read`. Use qualified paths where they clarify a name or resolve ambiguity.
- Prefer `as _` when the target type is inferred unambiguously; write an explicit target type when it aids readability or macro expansion.
- Compare bit flags with `!= 0` / `== 0`, never `> 0`.
- Use scoped blocks and early returns to limit mutable state and lifetimes.
- Use `let ... else` when a pattern must match for the rest of the block or loop iteration to proceed. Use `if let` for optional work and `match` when several branches need their own handling.
- Inline a single-use binding when the consuming call reads clearly and the move preserves evaluation and drop order. Keep a binding when its name explains the value or it shortens a repeated access.
- Leave function inlining to the compiler. Do not add `#[inline]`, `#[inline(always)]`, or `#[inline(never)]`.
- Wrap cfg-gated expression statements in parentheses when the attribute applies to an expression:
  ```rust
  #[cfg(feature = "extended")]
  (config.extra = value);
  ```
- Keep a blank line between items and between logical sections in long functions; group related fields and statements with blank lines.

## Naming and local conventions

- All type names (structs, enums, traits, type aliases, associated types, and generic type parameters) must be `UpperCamelCase`. Treat acronyms as ordinary words, never as all-caps runs: `HtmlParser`, `HttpClient`, `UserId`, `Mmap` — not `HTMLParser`, `HTTPClient`, `UserID`, `MMAP`.
- Short names are fine in narrow scopes and established domain idioms: `it` for closure/iterator bindings, `ty`, `ev`, `val`, `ptr`, `buf`, `opts`, `attr`.
- Prefer descriptive names over cryptic abbreviations for public API and concepts with domain meaning (e.g. `ring_buffer`, `active_config`).
- Give trait declaration parameters meaningful names and use them consistently across related methods. Use `_` or `_name` in an implementation or default body that intentionally ignores an argument.
- Include the unit in names for raw numeric quantities when the type carries no unit, such as `timeout_secs` or `max_size_gb`. Use unit-bearing types such as `Duration` within the implementation when practical.

## Modules and file layout

- Declare submodules at the top of `mod.rs`/`lib.rs` in alphabetical order:
  ```rust
  pub mod group;
  mod state;
  ```
- Use `pub use` deliberately to expose a clear library API or preserve a supported public path when the implementation moves.
- Keep items private by default. Use `pub(super)` or `pub(in path)` for the nearest ancestor module shared by the callers, `pub(crate)` for crate-wide access, and `pub` for the public API.
- Keep private helpers in the owning module; extract a private submodule only when responsibility or file size justifies it.
- Keep substantial code generation logic in a dedicated module.
- Keep small unit test suites in an inline `#[cfg(test)] mod tests` when proximity helps. For larger suites, declare a child module under `#[cfg(test)]`. A `mod test;` declaration in `foo.rs` or `foo/mod.rs` loads `foo/test.rs`.

## Data modeling and API choices

- Prefer compile-time guarantees when the API stays straightforward to use. Encode invariants in types, trait bounds, or const parameters, and validate runtime inputs at the boundary.
- Use one implementation for cases governed by the same rule, and reuse the existing state model. Add a branch or state only when it represents distinct behavior or a lifecycle transition the existing path cannot express clearly.
- Prefer a struct with public fields and `Default` when the options are independent.
  ```rust
  let opts = Opts {
      timeout: Duration::from_secs(5),
      ..Opts::default()
  };
  ```
  Use private fields and checked constructors or builders when options must satisfy shared invariants. For a new public options struct expected to gain independent fields, consider `#[non_exhaustive]` with `Default` or a constructor.
- Derive traits on private types as needed. Implement common traits such as `Debug`, `Clone`, or `PartialEq` on public types when their semantics fit, including when the expected use is downstream. Derive the implementation when the generated behavior is appropriate.
- When multiple traits are derived, keep a consistent order:
  ```rust
  #[derive(Copy, Clone, Debug, Default, PartialEq, Eq, Hash)]
  ```
  `Copy` comes first when present. Use `#[default]` on the default enum variant when possible, otherwise a manual `Default` impl.
- Gate optional trait impls with `cfg_attr`:
  ```rust
  #[cfg_attr(feature = "serde", derive(serde::Serialize, serde::Deserialize))]
  ```
  Derive serialization only for plain data types, not resource owners or runtime state.
- Prefer `Box<[T]>` for owned, fixed sequence data in public structs; use `Vec<T>` for internal or growable collections. Box large enum variants to keep enum sizes small.
- Use `impl Trait` parameters for ergonomic conversions when it does not obscure intent:
  - `opts: impl Borrow<Opts>` accepts owned or borrowed configuration.
  - `value: impl TryInto<Request>` accepts convertible representations.
- Prefer concrete types or generics when they keep the interface clear. Use `dyn Trait` for runtime-selected implementations, heterogeneous collections, or when it keeps type parameters from spreading through the API.
- Use `Result<T>` for I/O, fallible conversions, and validation; use `Option<T>` for lookups and simple precondition factories where `None` is idiomatic.
- Use `OwnedFd` for descriptor ownership and `BorrowedFd<'_>` or `AsFd` for lifetime-bound borrowing. Use the platform equivalents for other handles. Reserve raw handles and `AsRawFd` for interop boundaries.
- Keep read-like operations on `&self`; document when interior mutability relies on single-threaded ownership or aliasing invariants, and keep the type `!Send`/`!Sync` accordingly.
- For record-like or ABI data with custom `Debug`, support derived-like `{:?}`, pretty `{:#?}`, and a compact `{:-?}` form. Mark optional fields with a suffix convention (e.g. `?` in the debug macro) so it is omitted from pretty/compact output when `None`.

## Documentation

- Document every public field and enum variant, even when the type summary is enough. (Do not rely on `missing_docs` alone.)
- Keep examples self-verifying where possible. Use hidden `# ` lines for setup, cleanup, and assertions. Use `no_run` when an example compiles but running it needs privileges, hardware, or another environment prerequisite.
- Put feature- or target-specific imports and code inside the same `#[cfg]` block in doctests.
  ````rust
  /// ```rust
  /// # #[cfg(feature = "advanced")]
  /// # {
  /// # use example::advanced_api;
  /// advanced_api();
  /// # }
  /// ```
  ````
- Cite upstream specifications, ABI layouts, or source commits with pinned URLs next to the behavior they explain.
- Keep the main `README.md` example synchronized with the crate-level docs.
- For internal unsafe code, write an adjacent comment explaining the invariant that makes it sound; there is no requirement to use a literal `// SAFETY:` tag. Public `unsafe fn` still documents caller obligations in `# Safety`.

## Error handling and panics

- Keep reusable library APIs on standard error types (`std::io::Result` or an established public error enum). Reserve `anyhow`/`eyre` for executables and add context where it helps identify the failed operation.
- Map errors to meaningful categories (`Unsupported`, `InvalidInput`, `AlreadyExists`, etc.) when callers need to branch, and keep messages concise and lowercase.
- Keep errors that callers handle explicitly in typed variants through intermediate layers. Match those variants at the boundary that assigns response or retry behavior, and use an opaque catch-all for unexpected failures.
- Return a final fallible call directly when its result already has the required type. Apply any needed `map_err` or context in the tail expression.
- Use `unwrap`/`expect` only in tests, doctests, or documented invariant failures. Validate preconditions at construction so normal operations do not panic.
- Give writers an explicit fallible `finish` or `flush` when writing a footer or flushing buffered data can fail. Call it on the success path and keep destructor cleanup best-effort.
- Avoid panics in `Drop` and cleanup paths.

## Conditional compilation

- Gate feature- or target-specific items with `#[cfg]`. Add a complementary branch when the API must remain available in both configurations. Return each branch's `Result` directly when it matches the function's return type.
  ```rust
  #[cfg(feature = "advanced")]
  {
      advanced_impl()
  }
  #[cfg(not(feature = "advanced"))]
  {
      use std::io::ErrorKind;

      Err(ErrorKind::Unsupported.into())
  }
  ```
- Keep fallback branches warning-free. Consume unused arguments with `let _ = arg;` and scope branch-specific imports inside the branch.
- Put platform-specific code behind a thin dispatch module/function instead of scattering target checks across domain logic.
- Keep features additive and composable. Document feature requirements on the affected Rust APIs.

## Unsafe and FFI

- Centralize syscalls and foreign-function calls in a small wrapper layer or macro. Handle target differences within that layer and expose safe RAII types at the boundary.
- Keep `unsafe` blocks as small as possible and place invariant comments next to them.
- Isolate generated bindings in their own module; keep blanket lint allows only there, never in hand-written modules.
- When parsing or constructing binary/ABI layouts, paste the C layout and a pinned source link above the code, use explicit size/alignment helpers, avoid unaligned dereferences, and test empty/truncated/max cases.
- Justify every `unsafe impl Send`/`Sync` with a comment explaining the thread-safety argument.

## Tests

- Do not add redundant tests. Each test should cover a distinct behavior, boundary, or regression path; remove tests that duplicate existing coverage or restate the implementation.
- Do not write tautological tests. An assertion must be capable of failing if production logic is wrong. Avoid asserting constants equal themselves, recomputing expected values with the same formula as production code, or asserting only trivial language/derive behavior without verifying a real contract.
- Prefer focused behavioral tests and self-verifying doctests over smoke tests that merely execute code without checking an outcome. If a test exists to check that valid input is accepted, assert the resulting value or specific error condition, not just that the call returned.
- Use doctests and integration tests for public behavior. Keep unit tests close to the code they verify. `unwrap` and `expect` are acceptable in tests.

## Macros

- Use function-local `macro_rules!` for repetitive local boilerplate; use module-level macros for trait-impl plumbing or shared syntax.
- Use the collection's direct `insert` or `push` for a single addition when it preserves the macro's semantics. Reserve collection-building macros for cases where their syntax makes the data clearer.
- Use path-based imports for macros exposed by path. Keep control flow in expansions predictable.
- For derive macros, report invalid attributes and unsupported inputs as compiler errors at the relevant syntax spans. Emit independently detectable errors together when validation can continue safely.
- Reserve `#[rustfmt::skip]` for structured constant tables or generated-style blocks, never ordinary functions or structs.
- Do not add blanket lint allows to hand-written code; use narrow `#[allow(...)]` with a nearby reason only when unavoidable.

## Pre-submission checklist

- [ ] Imports follow the grouping and merging conventions above.
- [ ] Public items and fields are documented; examples are self-verifying and README examples stay in sync.
- [ ] Options preserve their invariants, error types suit callers, and visibility is scoped to the intended API.
- [ ] All type names are `UpperCamelCase` with acronyms treated as words (`HtmlParser`, not `HTMLParser`).
- [ ] Public types implement applicable common traits, and derived behavior fits the type.
- [ ] Generics and trait objects keep the API straightforward for callers.
- [ ] Supported configurations compile without warnings and preserve the promised API.
- [ ] No `unwrap`/`expect` in production paths; no panics in cleanup paths.
- [ ] `unsafe` blocks are minimal and documented with local invariants or `# Safety`.
- [ ] Unit tests are close to the code they verify, and doctests compile in supported configurations.
- [ ] Tests are non-redundant and non-tautological: each covers distinct behavior and could fail if the implementation broke.
