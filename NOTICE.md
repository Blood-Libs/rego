# Third-Party Notices and Attribution

This package (`rego`) is an independent, clean-room implementation of the
Open Policy Agent (OPA) Rego v0/v1 policy language engine written in pure Blood (`v0.0.26`).

## Upstream Reference Studied

### `microsoft/regorus`
- **Repository:** <https://github.com/microsoft/regorus>
- **Commit Studied:** `a44ae53950356c79c5b357585a443a578808ce54`
- **License:** `MIT AND Apache-2.0 AND BSD-3-Clause`
- **Original Notices:**
  > Copyright (c) Microsoft Corporation.
  > Licensed under the MIT License.
  >
  > Portions derived from Go's standard library (BSD-3-Clause):
  > Copyright (c) 2009 The Go Authors. All rights reserved.
  >
  > Portions licensed under the Apache License, Version 2.0 (Apache-2.0).
- **Scope Studied:** Rego v0/v1 lexer and parser grammar (`src/lexer.rs`, `src/parser.rs`, `src/ast.rs`), canonical `Value` ordering and JSON conversion (`src/value/`), interpreter evaluation semantics (`src/interpreter.rs`, `src/engine.rs`), standard built-in specifications (`src/builtins/`), and ACI / interpreter test suites (`tests/aci/`, `tests/interpreter/`).

## Dependencies

- **`regex`** (Blood official first-party package, `caps: []`, `0 unsafe`) — used for `regex.match` and regular expression built-ins.

## Independent Port Notice

All Blood source files in this repository are authored natively in pure Blood
(`caps: []`, `0 unsafe`, zero FFI, freestanding `wasm32-unknown-unknown` compatible).
No Rust source code or compiled artifacts from the upstream repository are
included in this package.
