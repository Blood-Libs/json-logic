# Third-Party Notices and Upstream Attribution

`json_logic` (`github:Blood-Libs/json-logic`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### 1. `GoPlasmatic/datalogic-rs`
- **Repository:** <https://github.com/GoPlasmatic/datalogic-rs>
- **Commit Studied:** `d12e012254e32666585d5bb160486db8d5608bb5`
- **Original License:** Apache License, Version 2.0 (`Apache-2.0`)
- **Copyright / Authors:** Plasmatic / `GoPlasmatic/datalogic-rs` contributors
- **Notes:** Studied for compiled AST architecture, exact truthiness and loose/strict equality coercion tables, `val`/`exists` JSONLogic 2.0 scope-level addressing and iterator metadata semantics, static constant-folding and dead-code-elimination invariants, execution tracing design, and conformance test suites (`compatible.json`, `truthiness.json`, `val.json`, `exists.json`, `chained.json`, `additional.json`, `var-computed-path.json`, `scopes.json`, `empty-objects.json`, `unknown-operators.json`, `literal-arguments.json`, `comparison/*`, `array/merge.json`, `arithmetic/plus.json`, `structured-objects.json`). No Rust source code was copied verbatim; all code in this repository is an independent pure-Blood implementation licensed under `Apache-2.0`.

### 2. JSONLogic Specification
- **Reference:** Jeremy Wadhams & JSONLogic community, *JsonLogic* (<https://jsonlogic.com/> and <https://github.com/jwadhams/json-logic-js>)
- **Original License:** MIT License
- **Scope:** Standard JSONLogic operators (`var`, `missing`, `missing_some`, `if`, `?:`, `==`, `===`, `!=`, `!==`, `!`, `!!`, `or`, `and`, `>`, `>=`, `<`, `<=`, `max`, `min`, `+`, `-`, `*`, `/`, `%`, `map`, `reduce`, `filter`, `all`, `none`, `some`, `merge`, `in`, `cat`, `substr`, `log`), truthiness rules, short-circuiting, and official conformance fixtures.

## Trademarks

All product names, logos, and trademarks are the property of their respective owners. This project is not affiliated with or endorsed by Plasmatic or the original JSONLogic authors.
