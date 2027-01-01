# `rego` — Pure Blood Open Policy Agent (OPA) Rego v0 / v1 Engine

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/rego/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/rego/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/rego@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/rego/](https://blood-libs.github.io/rego/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.216 ms | 4.338 ms | **Blood 20.06× faster** |
| WASM32 `Oz` gz | 370.4 KiB | 403.9 KiB | -8% |
| Native ELF / RSS | 1556.0 KiB / 3232 KiB | 2124.0 KiB / 3812 KiB | -27% ELF |
| LLVM Tests | 37/37 passed (4.72s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A clean-room, performance-first implementation of the **Open Policy Agent (OPA) Rego** policy language engine in pure **Blood `v0.0.26`**.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, zero FFI, freestanding `wasm32-unknown-unknown` & LLVM native compatible.
- **Single pure first-party dependency:** Blood's official `regex` package (`caps: []`, `0 unsafe`) for linear-time `regex.match`, `regex.is_valid`, and `regex.split`.
- **Performance-first architecture:**
  - Zero-copy AST borrowing during evaluation (`Program` immutable read-borrow split from mutable `EvalState`) — zero AST cloning per evaluation.
  - Per-evaluation rule memoization cache (`data.<pkg>.<rule>`) with automatic cache isolation whenever `with` overrides are active (preventing `with` state leaks).
  - Canonical `Value` representation: `Set` elements and `Object` entries (supporting arbitrary `Value` keys) are kept canonically sorted for `O(log n)` binary-search lookup and deterministic total ordering (`Null < Bool < Number < String < Array < Object < Set`).
  - Exact lossless `i64`/`f64` cross-type comparison (no precision loss above `2^53`), O(N) comprehension parsing without exponential backtracking, `MAX_DEPTH = 128` recursion/nesting guards across lexer/parser/JSON/evaluator, and cyclic rule recursion detection.

## Installation

Add `rego` to your Blood package:

```sh
blood pkg add github:Blood-Libs/rego@v0.2.0
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "rego"
            source: .Git { url: "https://github.com/Blood-Libs/rego.git", tag: "v0.2.0" }
            caps: []
        }
    ]
}
```

## Quick Start

### 1. Basic RBAC / ABAC Evaluation

```blood
let eng: rego.Engine = rego.Engine.new()
let _ = eng.add_policy("authz.rego", """
package authz
import rego.v1

default allow := false

allow if {
    some role in input.user.roles
    some perm in data.role_perms[role]
    perm == input.action
    net.cidr_contains("10.0.0.0/8", input.client_ip)
}
""")?

eng.add_data_json("{\"role_perms\":{\"admin\":[\"read\",\"write\"],\"viewer\":[\"read\"]}}")?
eng.set_input_json("{\"user\":{\"roles\":[\"admin\"]},\"action\":\"write\",\"client_ip\":\"10.42.1.7\"}")?

assert eng.eval_bool_query("data.authz.allow")?
```

### 2. Query Evaluation with Variable Bindings & `eval_rule`

```blood
let eng: rego.Engine = rego.Engine.new()
let _ = eng.add_policy("rules.rego", """
package pricing
import rego.v1

tier := "gold" if {
    input.spend >= 1000
} else := "silver" if {
    input.spend >= 250
} else := "standard"

eligible_discounts contains code if {
    some code, rule in data.discounts
    input.spend >= rule.min_spend
}
""")?

eng.add_data_json("{\"discounts\":{\"SAVE10\":{\"min_spend\":100},\"VIP50\":{\"min_spend\":500}}}")?
eng.set_input_json("{\"spend\":600}")?

assert eng.eval_rule("data.pricing.tier")? == rego.Value.String("silver")
assert eng.eval_rule("data.pricing.eligible_discounts")? == rego.Value.make_set([
    rego.Value.String("SAVE10"),
    rego.Value.String("VIP50"),
])

let qr: rego.QueryResults = eng.eval_query("some i; x := [10, 20, 30][i]; x > 15")?
assert qr.len() == 2u64
```

### 3. One-Shot Evaluation Helper

```blood
let qr: rego.QueryResults = rego.eval_once(rego.EvalRequest {
    policy: "package greet\nmsg := sprintf(\"hello, %s\", [input.name])\n",
    input_json: "{\"name\":\"blood\"}",
    query: "data.greet.msg",
})?
assert qr.first_value() == .Some(rego.Value.String("hello, blood"))
```

## Public API Overview

- **Engine (`engine.blood`, `lib.blood`):**
  - `Engine.new()`, `add_policy(path, rego_src)`, `add_data(value)`, `add_data_json(json_str)`, `clear_data()`, `set_input(value)`, `set_input_json(json_str)`, `get_packages()`
  - `eval_query(query_str) -> QueryResults`, `eval_rule(path) -> Value`, `eval_bool_query(query_str) -> bool`, `eval_allow_query(query_str) -> bool`, `eval_once(EvalRequest)`
  - `QueryResults.is_empty()`, `len()`, `first_value()`, `to_json()`
- **Value & JSON Codec (`value.blood`):**
  - `Value`: `Undefined`, `Null`, `Bool(bool)`, `Int(i64)`, `Float(f64)`, `String(str)`, `Array(Vec<Value>)`, `Set(Vec<Value>)`, `Object(Vec<(Value, Value)>)`
  - `Value.from_json(str)`, `Value.to_json()`, `value_cmp(a, b)`, `Value.make_set`, `Value.make_object`, `set_contains`/`set_insert`/`set_union`/`set_intersection`/`set_difference`, `object_get`/`object_get_str`/`object_insert`/`object_remove`, `merge_data`
- **Lexer & Parser (`lexer.blood`, `parser.blood`, `ast.blood`, `error.blood`):**
  - `tokenize(src)`, `parse_module(source_name, src)`, `parse_query(src)`
  - `Span`, `RegoError` (`LexError`, `ParseError`, `EvalError`, `ConflictError`, `RecursionError`, `DepthLimitExceeded`, `JsonError`, `InvalidPolicy`)
- **Built-ins (`builtins.blood`):**
  - `is_builtin(name)`, `eval_builtin(name, args)`, `eval_binary_op(op, a, b)`, `eval_unary_minus(v)`

## Parity & Coverage vs `microsoft/regorus`

| Area | Status | Notes |
|---|---|---|
| **Value model & OPA canonical ordering** | Full | `Null < Bool < Number < String < Array < Object < Set`; exact `i64`/`f64` comparison above `2^53`; arbitrary `Value` object keys; strict RFC 8259 JSON parser/serializer |
| **Lexer & Parser (Rego v0 & v1)** | Full | `package`, `import data.* [as alias]`, `import input.*`, `import rego.v1`, `import future.keywords.*`, `#` comments, quoted & raw `` `...` `` strings, trailing commas, single-statement `if`, ref-head rules, `MAX_DEPTH = 128` |
| **Rules & Functions** | Full | `default`, complete rules, `else` chains, partial sets (`contains` & v0 `s[x]`), partial objects (`o[k] := v`), user-defined functions (multi-clause pattern matching & recursion), multi-file same package, conflict & cycle detection |
| **Expressions & Logic Engine** | Full | Full backtracking over `_` and unbound indices, `some x` / `some x in coll` / `some k, v in coll`, `every x in coll { ... }` with lexical shadowing, `not`, `in` / `k, v in`, bidirectional unification (`[1, x] = [y, 2]`, `{"k": v} = obj`), array/set/object comprehensions, scoped `with` overrides (input, data, nested paths, function & built-in mocks) with zero state leak |
| **Standard Built-ins (100 built-ins)** | Broad | **Aggregates (8):** `count`, `sum`, `product`, `max`, `min`, `sort`, `all`, `any` · **Arrays/Sets/Objects (12):** `array.concat`, `array.slice`, `array.reverse`, `intersection`, `union`, `object.get`, `object.keys`, `object.remove`, `object.union`, `object.union_n`, `object.filter`, `object.subset` · **Strings (24):** `concat`, `contains`, `endswith`, `startswith`, `lower`, `upper`, `replace`, `split`, `sprintf`, `substring`, `trim`, `trim_left`, `trim_right`, `trim_prefix`, `trim_suffix`, `trim_space`, `indexof`, `indexof_n`, `format_int`, `strings.count`, `strings.reverse`, `strings.any_prefix_match`, `strings.any_suffix_match`, `strings.replace_n` · **Numbers/Types/SemVer/Bits (22):** `abs`, `ceil`, `floor`, `round`, `numbers.range`, `numbers.range_step`, `to_number`, `is_number`, `is_string`, `is_boolean`, `is_array`, `is_set`, `is_object`, `is_null`, `type_name`, `semver.compare`, `bits.*` · **Encoding/Regex/Net/Crypto (21):** `json.*`, `base64.*`, `base64url.*`, `urlquery.*`, `hex.*`, `regex.match`, `regex.is_valid`, `regex.split`, `net.cidr_contains`, `net.cidr_intersects`, `net.cidr_is_valid` (IPv4 + IPv6), `crypto.sha256`, `crypto.sha1` · **Operators (13):** `plus`, `minus`, `mul`, `div`, `rem`, `and`, `or`, `equal`, `neq`, `lt`, `lte`, `gt`, `gte` |
| **Phase 2 (Not yet implemented)** | Planned | RVM bytecode compiler/VM, `time.*` / `glob.*` / `graph.*` / `json.patch` / `units.parse_bytes` / `uuid.rfc4122`, cryptographic JWT verification (`io.jwt.*`), `http.send` (intentionally omitted to keep `caps: []`), Rego target/schema extensions (`azure_policy`), arbitrary-precision `BigDecimal` numbers beyond `i64`/`f64`, strict-mode built-in error flag |

## Verification

```sh
blood check
blood test --engine vm
blood test --engine native
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`6106586146914065089`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 48-rego Benchmark Workload (OPA Rego v1 RBAC + ABAC Policy Evaluation)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.216 ms/call | 4.338 ms/call | **Blood 20.06× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 3232 KiB | 3812 KiB | -15% |
| **Native ELF binary** (stripped release) | 1556.0 KiB | 2124.0 KiB | -27% |
| **Release build time** (cold) | 13.4s | 37.0s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.426 ms/call | 7.667 ms/call | **Blood 18.00× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 1368.0 KiB / **485.4 KiB** | 1663.2 KiB / 577.1 KiB | -16% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 902.3 KiB / **370.4 KiB** | 1005.0 KiB / 403.9 KiB | -8% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=37 executed=37 passed=37 failed=0 skipped=0 refused=0` (4.72s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 20.06× faster natively** (`0.216 ms` vs `4.338 ms`) and **Blood is 18.00× faster in WASM32** (-8% `Oz` gz), with `0 unsafe`, `caps: []`, -27% native ELF, and -15% Peak RSS.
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

## License & Attribution

Licensed under the **Apache License, Version 2.0** ([LICENSE](LICENSE)).

This package is an independent, clean-room Blood implementation informed by studying [`microsoft/regorus`](https://github.com/microsoft/regorus) (`a44ae53950356c79c5b357585a443a578808ce54`, `MIT AND Apache-2.0 AND BSD-3-Clause`). See [NOTICE.md](NOTICE.md) for full attribution details.
