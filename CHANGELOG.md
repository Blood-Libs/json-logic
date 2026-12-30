# Changelog

All notable changes to `json_logic` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **Typed Flat-Arena Compiler (`ast.blood`, `compiler.blood`, `error.blood`):**
  - Pre-compiles JSONLogic rules from `str` (`compile_str`) or `std.json.Value` (`compile_value`) into a flat contiguous `CompiledLogic` arena (`Vec<RuleNode>`, flat `children`, pre-parsed `PathSeg` pool) with `OpKind` enum dispatch and zero per-eval JSON re-parsing or operator-name lookup.
  - Enforces configurable nesting depth limit (`DEFAULT_MAX_DEPTH = 128`) and supports optional structured object templating (`CompileOptions.preserve_structure`).
  - Lossless AST reconstruction via `CompiledLogic.to_json_value()` and `CompiledLogic.to_json()`.
- **Complete JSONLogic + JSONLogic 2.0 Evaluator (`eval.blood`, `coerce.blood`):**
  - **Data access:** `var` (dotted paths, array indices, lazy defaults, empty/null root, computed paths), `missing`, `missing_some` (including fractional ceiling and dynamic lists), plus JSONLogic 2.0 `val` (literal keys, path chains, `[[level], ...]` scope climbing, `index`/`key` iterator metadata) and `exists`.
  - **Logic & control flow:** Exact short-circuiting `if` / `?:` (multi-clause `if/elif/.../else`), `and`, `or`, `??` (coalesce), `!`, `!!` (exact JSONLogic truthiness: `null`, `false`, `0`, `""`, `[]`, `{}` are falsy; `"0"` is truthy), `==`, `===`, `!=`, `!==` (exact loose coercion table + exact `i64` precision above `2^53`).
  - **Arithmetic & comparisons:** Chained between `>`, `>=`, `<`, `<=`, variadic and logic-chained `min`/`max`, exact `i64`-fast-path `+`, `-`, `*`, `/`, `%` with automatic `f64` overflow promotion and division-by-zero protection.
  - **Arrays & strings:** Scoped `map`, `filter`, `reduce` (`current` / `accumulator`), `all` (empty array -> `false`), `none`, `some`, `merge`, `in` (substring and strict array membership), `cat`, UTF-8-safe `substr` (positive/negative start & length), pure buffered `log` (`EvalContext.logs`, zero I/O), and `type`.
  - **Extensibility & anti-DoS:** `Engine.register_op` stateless custom operators, `CustomOps` service layer for stateful custom operators, `EvalLimits` (`max_steps`, `max_depth`, `max_output_items`), and configurable `EvalConfig`.
- **Static Optimizer & Dependency Analyzer (`optimizer.blood`):**
  - `extract_variables(compiled)` and `extract_all_variables(compiled)` statically discover all referenced data paths across `var`, `val`, `exists`, `missing`, and `missing_some`.
  - `optimize(compiled)` and `optimize_with_config(compiled, config)` perform pure constant folding (including closed iterator pipelines), dead-branch elimination on `if`/`?:`, identity/absorbing simplification on `and`/`or`/`??`, `!`/`!!` strength reduction, partial `cat`/`+`/`*` folding, and arena compaction while preserving `log`, custom ops, and live-branch error semantics.
- **Trace Explainer (`trace.blood`):**
  - `evaluate_with_trace`, `evaluate_with_trace_result`, `Engine.evaluate_with_trace`, and `trace_to_json` (via `std.json.Writer`) produce full audit trees recording operator, expression, active scope input, result, optional error, iteration index, and evaluated children.
- **Verification Suite (`spec_tests.blood`, `optimizer_trace_engine_tests.blood`, `property_fuzz_tests.blood`):**
  - Official JSONLogic + `datalogic-rs` compliance tests, optimizer/trace/limits/custom-op unit tests, and `std.Tape` property & fuzz tests proving optimizer equivalence, trace equivalence, and trap-free execution on arbitrary JSON and raw text.
