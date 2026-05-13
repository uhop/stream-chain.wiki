# Release notes

Long-form per-release changelog for [stream-chain](https://npmjs.org/package/stream-chain).
The repo's `README.md` carries cliff-notes for users skimming GitHub; this
page is the canonical history with internal-change context, motivation, and
credits.

## 3.6.3 — 2026-05-13

**TypeScript inference fixes for nested and cross-type pipe compositions.**
Pure type-system patch — no runtime changes. Two distinct bugs found via
strict probes of the existing 3.6.2 typings:

### chain-of-chain `W` / `R` propagation

`Ret<ChainOutput<W, R>>` and `Arg0<ChainOutput<W, R>>` were collapsing to
`any` because `ChainOutput<W, R> = Omit<Duplex, ...> & ChainOutputExtensions<R>`
is structurally assignable to `Duplex`, so the broad
`F extends Readable | Transform | Duplex ? any` branch in both
`Arg0` and `Ret` matched before any chain-specific check. `W` was also
not structurally present (the alias parameter was unused in the body).

Fix: mirror the `TypedDuplex` phantom pattern. Added
`__streamTypeW(): W` and `__streamTypeR(): R` phantom methods to
`ChainOutputExtensions` (now parameterized by both `W` and `R`); added
`F extends ChainOutput<infer W, any>` / `F extends ChainOutput<any, infer R>`
as the first branch in `Arg0` and `Ret` so chain-of-chain composition
recovers both type parameters.

### `OutputType` not distributing over `fun(...)` return shape

`fun(...fns)` returns `(arg) => Many<R> | Promise<Many<R>>`. When that
function appeared inside another `fun`, `gen`, or `chain`, the outer's
`Ret` ran `OutputType<F>` over the union — and `UnpackReturnType` checked
`ReturnType<F> extends Promise<unknown>` against the _whole_ union. The
check failed on the `Many<R>` arm, the unwrap fell through unchanged, and
the inner `Promise<Many<R>>` leaked downstream as `R | Promise<Many<R>>`.
For `fun-of-fun` the pollution compounded to
`Many<R | Promise<Many<R>>> | Promise<Many<R | Promise<Many<R>>>>`.

Fix: rewrite `UnpackReturnType` as a thin shim over a naked-T inner alias
that distributes over union members and recurses on `Promise<infer U>`.
Same form (`AsyncGenerator → Generator → Promise-recurse → T`) handles
`Promise<Promise<X>>` and the union arms uniformly.

### Test coverage — composition matrix

Every pipe-like API (`chain`, `fun`, `gen`, `asStream`) is now exercised
in every structurally-permitted position (first / middle / last) of every
other pipe-like API. New tests cover:

- Nested-position guards: `chain([fn, X, fn])`, `fun(fn, X, fn)`,
  `gen(fn, X, fn)` for `X ∈ {fun, gen, asStream, nested chain}`.
- First-position guards: chain output as first item, `fun(fun-out, fn)`,
  `gen(gen-out, fn)`, plus the cross-type pairings.
- Threading verification: a deliberately-mismatched-middle repro confirmed
  TypeScript pinpoints the mismatch on the middle item via the
  `ChainList` / `FnList` `Ret<F1, I>` walk.

Typings test count: 56 → 68 (`tests/test-typings-chain.mts` +
`tests/test-typings-gen-fun.mts`).

### Fleet conventions

Tarball now includes `AGENTS.md` and `ARCHITECTURE.md` alongside the
existing `llms.txt` / `llms-full.txt` per
[[topics/tarball-ai-docs-convention]] — useful for AI tools in downstream
projects discovering the package via `npm install`.

### Dev deps

`@types/node ^25.6.0 → ^25.7.0`, `nano-benchmark ^1.0.15 → ^1.0.16`,
`tape-six ^1.8.0 → ^1.9.0`, `tape-six-proc ^1.2.8 → ^1.2.9`.

## Earlier releases

Per-release cliff-notes reproduced from `README.md`. Pre-3.6.3 entries
weren't written in the long-form style; the README versions are the
canonical record for those versions.

- 3.6.2 _Improved TS typings: `ChainOutput<W, R>` propagates `R` to events and methods (thx [Scover](https://github.com/5cover)). Updated deps._
- 3.6.1 _Technical release: updated deps._
- 3.6.0 _Performance: sync-first `fun()` (~2.5× faster for sync pipelines, now returns `Many | Promise<Many>`). Sync fast path in `gen()` (~1.6× faster). Documented `null`/`undefined` handling differences. Wiki: renamed V2 files for Windows compatibility._
- 3.5.1 _Fixed `finish` event not firing after `stop`. Web stream detection uses duck-typing instead of `instanceof` (supports non-standard web streams) (thx [Alex Yang](https://github.com/himself65)). Performance: unified fast path in `asStream()`._
- 3.5.0 _Variadic `combineMany()` and `combineManyMut()`. Fixed `readableFrom()` unhandled rejection bug. Improved TS typings, docs, and `package.json` metadata._
- 3.4.1 _Improved TS typings, added TypeScript typing tests, cleaned up dead code._
- 3.4.0 _Added `Many`-related helpers and `chainUnchecked()` for TS._
- 3.3.2 _Technical release: updated deps, more tests._
- 3.3.1 _Minor enhancement: more flexible split on lines._
- 3.3.0 _Added a way to ignore JSON parsing errors silently._
- 3.2.0 _Added TS typings and `clearFunctionList()`._
- 3.1.0 _Added a seamless support for web streams._
- 3.0.1 _First release of 3.0. See [wiki](https://github.com/uhop/stream-chain/wiki) for details._
- 3.0.0 _New major version. Unreleased._
- 2.2.5 _Relaxed the definition of a stream (thx [Rich Hodgkins](https://github.com/rhodgkins))._
- 2.2.4 _Bugfix: wrong `const`-ness in the async generator branch (thx [Patrick Pang](https://github.com/patrickpang))._
- 2.2.3 _Technical release. No need to upgrade._
- 2.2.2 _Technical release. No need to upgrade._
- 2.2.1 _Technical release: new symbols namespace, explicit license (thx [Keen Yee Liau](https://github.com/kyliau)), added Greenkeeper._
- 2.2.0 _Added utilities: `take`, `takeWhile`, `skip`, `skipWhile`, `fold`, `scan`, `Reduce`, `comp`._
- 2.1.0 _Added simple transducers, dropped Node 6._
- 2.0.3 _Added TypeScript typings and the badge._
- 2.0.2 _Workaround for Node 6: use `'finish'` event instead of `_final()`._
- 2.0.1 _Improved documentation._
- 2.0.0 _Upgraded to use Duplex instead of EventEmitter as the base._
- 1.0.3 _Improved documentation._
- 1.0.2 _Better README._
- 1.0.1 _Fixed the README._
- 1.0.0 _The initial release._
