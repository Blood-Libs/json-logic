# `json_logic` — Pure Blood JSONLogic Compiler, Evaluator, Optimizer & Trace Explainer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/json-logic/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/json-logic/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/json-logic@v0.2.0 --name json_logic`
> **Docs & Benchmarks:** [blood-libs.github.io/json-logic/](https://blood-libs.github.io/json-logic/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.578 ms | 0.370 ms | Rust 1.56× faster |
| WASM32 `Oz` gz | 118.5 KiB | 306.3 KiB | -61% |
| Native ELF / RSS | 525.6 KiB / 3216 KiB | 1605.1 KiB / 5316 KiB | -67% ELF |
| LLVM Tests | 18/18 passed (1.22s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` implementation of [JSONLogic](https://jsonlogic.com/) and JSONLogic 2.0 extensions (`val`, `exists`, `??`, `type`, scope climbing, structured object templates), inspired by [`GoPlasmatic/datalogic-rs`](https://github.com/GoPlasmatic/datalogic-rs).

- **100% Pure:** `caps: []`, `0 unsafe`, `0 extern service`, zero OS/disk I/O, zero external dependencies (uses `std` and `std.json` only).
- **Portable:** Runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Pre-Compiled Flat Arena AST:** Compiles rules once into a contiguous `Vec<RuleNode>` with `OpKind` enum tags and pre-parsed dotted path segments (`PathSeg`), avoiding per-evaluation JSON parsing, operator-name string hashing, or path splitting.
- **Static Optimizer & Dependency Analyzer:** Constant folding, dead-branch elimination, boolean simplification, partial folding, arena compaction, and static variable extraction (`extract_variables`).
- **Auditable Trace Explainer:** Produces structured `TraceNode` trees (with `trace_to_json` via `std.json.Writer`) for credit scoring, antifraud, and policy audit logs.
- **Anti-DoS Budgets:** Deterministic `EvalLimits` (`max_steps`, `max_depth`, `max_output_items`) guard against untrusted rules and data.

## Installation

Add `json_logic` to your `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "json_logic"
            source: .Git { url: "https://github.com/Blood-Libs/json-logic.git", tag: "v0.2.0" }
            caps: []
        }
    ]
}
```

## Quick Start

### Compile Once, Optimize, Evaluate Many

```blood
let raw: json_logic.CompiledLogic = json_logic.compile_str(
    "{\"if\":[{\"and\":[{\">=\":[{\"var\":\"score\"},700]},{\"<\":[{\"var\":\"dti\"},0.4]}]},\"APPROVED\",\"REVIEW\"]}",
)?
let compiled: json_logic.CompiledLogic = json_logic.optimize(raw)
let deps: Vec<str> = json_logic.extract_variables(compiled) // ["score", "dti"]

let data: std.json.Value = std.json.Value.parse("{\"score\":750,\"dti\":0.25}")?
let decision: std.json.Value = compiled.eval(data)? // "APPROVED"
```

### One-Shot Evaluation

```blood
let ok: std.json.Value = json_logic.eval_json(
    "{\"<\":[1,{\"var\":\"x\"},10]}",
    "{\"x\":5}",
)? // true
```

### Audit Trace Explanation (`evaluate_with_trace` + `trace_to_json`)

```blood
let rule: json_logic.CompiledLogic = json_logic.compile_str(
    "{\"if\":[{\">=\":[{\"var\":\"age\"},18]},\"adult\",\"minor\"]}",
)?
let data: std.json.Value = std.json.Value.parse("{\"age\":21}")?
let (result, trace): (std.json.Value, json_logic.TraceNode) = json_logic.evaluate_with_trace(rule, data)?
let audit_json: str = json_logic.trace_to_json(trace)
```

### Custom Operators & Pure `log` Capture

```blood
fn op_double(args: Vec<std.json.Value>, _data: std.json.Value) -> Result<std.json.Value, json_logic.LogicError> {
    match json_logic.coerce_to_i64(args[0u64]) {
        .Some(n) => .Ok(std.json.Value.from_i64(n * 2i64)),
        .None => .Err(.NaN { op: "double" }),
    }
}

let engine: json_logic.Engine = json_logic.Engine.new()
engine.register_op("double", op_double)
let rule: json_logic.CompiledLogic = engine.compile_str("{\"log\":{\"double\":{\"var\":\"x\"}}}")?

let ctx: json_logic.EvalContext = json_logic.EvalContext.new()
let out: std.json.Value = engine.eval_with_context(rule, std.json.Value.parse("{\"x\":21}")?, mut ctx)?
// out == 42, ctx.logs == [42] (zero I/O)
```

For stateful custom operators without global state, implement the pure `json_logic.CustomOps` service layer and wrap evaluation with `provide { MyOps } { rule.eval_with_custom(data, mut ctx)? }`.

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `LogicError`, `EvalLimits`, `EvalConfig` (`TruthinessMode`, `NanHandling`, `DivisionByZeroMode`, `MissingVarMode`), `CompileOptions` |
| `ast.blood` | Flat-arena `CompiledLogic`, `RuleNode`, `OpKind`, `PathSeg`, `MetaHint`, `to_json_value` / `to_json` |
| `coerce.blood` | JSONLogic truthiness, exact `i64`/`f64` coercion, strict & loose equality (exact `>2^53` integers), ordered comparison, UTF-8-safe `substr` |
| `compiler.blood` | `compile_str`, `compile_value`, static `var`/`val` path & scope-level pre-compilation, `max_depth = 128` guard |
| `eval.blood` | `Engine`, `EvalContext` (step budget + pure `log` buffer), `CustomOps` service, `ScopeFrame` stack, all operator evaluators |
| `optimizer.blood` | `extract_variables`, `extract_all_variables`, `optimize` (constant folding, dead-branch elimination, boolean simplification, partial folding, arena compaction) |
| `trace.blood` | `TraceNode`, `evaluate_with_trace`, `evaluate_with_trace_result`, `trace_to_json` via `std.json.Writer` |

## Parity & Coverage vs JSONLogic Spec / `datalogic-rs`

| Area | Status | Details |
|---|---|---|
| Core Data Access (`var`, `missing`, `missing_some`) | Complete | Dotted paths, array indices, lazy defaults, empty/null root, computed paths, dynamic `missing`/`missing_some` lists |
| JSONLogic 2.0 Data (`val`, `exists`, scopes) | Complete | Literal keys (`""`, `"."`), path chains, `[[level], ...]` scope climbing, `[[1], "index"\|"key"]` iterator metadata |
| Control & Logic (`if`, `?:`, `and`, `or`, `!`, `!!`, `??`) | Complete | Exact short-circuit evaluation, multi-clause `if/elif/.../else`, exact JSONLogic truthiness (`[]`, `""`, `0`, `{}` falsy; `"0"` truthy) |
| Equality & Comparisons (`==`, `===`, `!=`, `!==`, `>`, `>=`, `<`, `<=`) | Complete | Loose coercion table, strict structural equality, exact `i64` comparisons above `2^53`, chained between (`1 < x < 10`) |
| Arithmetic & Extremum (`+`, `-`, `*`, `/`, `%`, `min`, `max`) | Complete | Variadic + unary forms, logic-chained array inputs, exact `i64` fast path with `f64` overflow promotion, div-by-zero protection |
| Arrays (`map`, `filter`, `reduce`, `all`, `none`, `some`, `merge`, `in`) | Complete | Lexical item & `reduce` (`current`/`accumulator`) scopes, `all([]) == false`, null-skipping `merge`, string & array `in`, object iteration |
| Strings & Misc (`cat`, `substr`, `log`, `type`) | Complete | UTF-8 scalar-indexed `substr` with negative start/length, pure buffered `log`, `type` inspection |
| Static Optimizer & Variable Extraction | Complete | `extract_variables`, `extract_all_variables`, constant folding, dead-branch elimination, `!`/`!!` reduction, partial `cat`/`+`/`*` fold, compaction |
| Trace Explainer | Complete | `evaluate_with_trace`, `evaluate_with_trace_result`, `trace_to_json` via `std.json.Writer` |
| Structured Object Templating (`preserve_structure`) | Complete | Opt-in via `CompileOptions { preserve_structure: true }` |
| Custom Operators & Resource Limits | Complete | `Engine.register_op`, `CustomOps` service layer, `EvalLimits` (`max_steps`, `max_depth`, `max_output_items`) |

## Known Limitations (Deferred Beyond `v0.1.0`)

The following optional `datalogic-rs` extension families are intentionally out of scope for `v0.1.0` to keep the core small, zero-dependency, and focused on standard JSONLogic + JSONLogic 2.0:
- Temporal/ISO-8601 `datetime` and `duration` operators (`now`, `parse_date`, `format_date`, `date_diff`).
- `tensor` numeric array operators, `flagd` fractional/semver operators, and `try`/`throw`/`switch`/`sort`/`slice`/`group_by`/`distinct` extension operators.
- Common subexpression elimination (CSE) across repeated subtrees (the optimizer currently focuses on constant folding, dead-branch elimination, strength reduction, partial folding, and compaction).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `datalogic-rs` 5.10.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`13765949243794240776`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 82-json-logic Benchmark Workload (JSONLogic Rule Compile & Multi-Context Evaluation)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.578 ms/call | 0.370 ms/call | Rust 1.56× faster |
| **Native Peak RSS** (`/usr/bin/time -v`) | 3216 KiB | 5316 KiB | -40% |
| **Native ELF binary** (stripped release) | 525.6 KiB | 1605.1 KiB | -67% |
| **Release build time** (cold) | 6.0s | 20.5s | 3.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.892 ms/call | 0.513 ms/call | Rust 1.74× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 425.2 KiB / **155.4 KiB** | 1187.5 KiB / 281.3 KiB | -45% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 272.2 KiB / **118.5 KiB** | 1180.0 KiB / 306.3 KiB | -61% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=18 executed=18 passed=18 failed=0 skipped=0 refused=0` (1.22s) | — | 0 failed, 0 refused |

> **Honest note:** Rust leads **1.56×** natively (`0.578 ms` vs `0.370 ms`) and Rust leads **1.74×** in WASM32 (-61% `Oz` gz), with `0 unsafe`, `caps: []`, -67% native ELF, and -40% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** ([`LICENSE`](LICENSE)). See [`NOTICE.md`](NOTICE.md) for upstream attribution to `GoPlasmatic/datalogic-rs` (`Apache-2.0`) and the JSONLogic specification.
