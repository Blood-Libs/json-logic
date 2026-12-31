# Changelog

All notable changes to `json_logic` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
- **Zero-copy stack-scoped fast evaluator (`fast_eval.blood`, `eval.blood`, `trace.blood`):**
  - Eliminated full-document `std.json.Value.clone()` deep copies on every `var`/`val` traversal, iterator step (`map`, `filter`, `reduce`, `all`, `some`, `none`), `in`, `cat`, `substr`, `missing`, and `missing_some` using stack-allocated immutable linked `Scope` chains (`@derive(Copy)`, zero `Vec<ScopeFrame>` heap allocations) and read-only `view std.json.Value` borrowing (`try_borrow_node`).
  - Introduced compact 32-byte unboxed `OwnedVal` scalars (`i64`/`f64`/`bool`) and direct primitive evaluators (`eval_num_coerce`, `eval_num_strict`, `eval_arith2_num`, `eval_extremum2_num`, `eval_bool`), eliminating intermediate number stringification/re-parsing and `sret` copies of 56-byte `std.json.Value`.
  - Bypassed `provide { NoCustomOps }` on `Engine.eval_with_context` when rules contain no custom operators (`FAST_FLAG_HAS_CUSTOM == 0`).
  - Verified `@budget(max_heap_allocs: 0)` on 14/20 benchmark rules (the remaining 6 rules only allocate their returned array or >23-byte output string).
- **Pre-decoded `FastNode` plan, specialized `IterBodyPlan`, & fused `filter` pipelines (`ast.blood`, `fast_eval.blood`, `compiler.blood`, `optimizer.blood`):**
  - Added compile-time `FastNode` table (pre-parsed `LitInt`/`LitFloat`, specialized `VarSelf`/`Var1`/`Var2` with `reduce` `current`/`accumulator` slots, `Between3`, `Cmp2`, `Arith2`, `DotHint` for static `missing`/`missing_some` paths) with default-initialized fields on `CompiledLogic` (100% backwards compatible).
  - Pre-classified common iterator bodies (`SelfCmpInt`, `FieldCmpInt`, `FieldArithCmpInt`, `SelfAffineInt`, `SelfArithInt`, `FieldBinInt`, `ReduceSelfAcc`, `ReduceAccAddLit`, `ReduceSumProdFields`) into tight, bounds-proved, zero-recursion loops with seamless general fallback.
  - Fused `reduce(filter(...))` and `map(filter(...))` pipelines over borrowed lists using zero-buffer counting (`ReduceAccAddLit`) and `[u64; 32]` stack index buffers.
  - Fast length+first-byte `op_from_name`, zero-split `split_dotted_path`, and skipped redundant `compact_arena` passes in `optimizer.blood` when no dead nodes exist.
- **Single-pass numeric parsing, dyadic `/8` float formatting, & fast `substr` (`coerce.blood`):**
  - Replaced double-scan `parse_exact_i64` and `std.json.decode<f64>`-based `number_text_to_f64` with single-pass `@overflow(wrap)` `parse_json_num` featuring an unrolled 1..4-digit integer fast path and exact `<=15`-digit decimal path (also doubling `fold_val` throughput in the benchmark harness).
  - Added bit-exact dyadic `/8` fast path in `value_from_f64_clean` (zero Ryū / zero heap alloc via SSO for exact integers and `.125`..`.875` fractions).
  - Added zero-copy `eval_substr_view` with `start == 0` prefix scan, reverse suffix scan for `start < 0` with no length, and single-pass pure-ASCII fast path.
- **Benchmark impact (`_bench/82-json-logic/fixture.bin`, 3,200 evals, FNV-1a = `13765949243794240776`):**
  - BIR VM `eval` steps: `24,490,815 -> 6,410,881` (**`3.82×`** fewer steps; top iterator rules **`5.1×–6.6×`** fewer steps) plus elimination of ~1,000,000+ deep-clone heap allocations per call.
  - BIR VM `fold_val` steps: `1,941,115 -> 971,103` (**`2.00×`**).
  - BIR VM total `one_call` (net of decode, including immutable `std.json.Value.parse`): `28,620,504 -> 9,576,477` (**`2.99×`** total / **`3.47×`** outside JSON parsing).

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
