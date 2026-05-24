# Release notes

Long-form per-release changelog for [stream-chain](https://npmjs.org/package/stream-chain).
The repo's `README.md` carries cliff-notes for users skimming GitHub; this
page is the canonical history with internal-change context, motivation, and
credits.

## 4.2.0 — 2026-05-23

**Minor release.** Transparent transport batching across the chain. A
high-cardinality pipeline pays a per-item cost at every stream boundary — one
object-mode `push()` (and a backpressure check) per terminal item. Batching
coalesces those into one `many()` chunk per _N_ items, crossing the boundary
once instead of _N_ times — measured **~3×** on a parser-shaped drain through
the real `chain()` (`bench/RESULTS.md`). It is **opt-in and off by default**;
the per-item path is unchanged (verified statistically identical to 4.1.0).

### New API

- **`batched(stream)` / `isBatched(stream)`** (in `defs.js`, also `chain.batched`
  / `chain.isBatched`). `batched()` marks a stream or sink as batch-capable — it
  accepts `many()` envelopes as single chunks and unbundles them itself. A pure
  capability flag; it returns the marked target so it can wrap an argument inline.

- **`chain(fns, {batch, batchOutput})`.** `batch` is the transport batch size
  (default `1000`; `<= 1` disables). When a function section's next stage is
  `batched()`, the section's drain is coalesced into one `many()` chunk per
  `batch` items (with a partial flush at the end). `batchOutput: true`
  additionally batches the chain's own readable output (the trailing section
  emits `many()`; the consumer iterates) — off by default so a per-item
  consumer isn't handed `many()`. Ignored under `noGrouping`, which stays a
  per-stage debug / 2.x-compat mode.

- **`unbatch()`** in `src/utils/unbatch.js`. The inverse: a synchronous
  pass-through that forces a function section, unbundling a `many()` chunk back
  into individual items. Drop it between a `batched()`-emitting stage and a
  per-item consumer that can't unbundle `many()` itself — the one place the
  chain doesn't auto-unbundle (a bare stream→stream boundary). Substrate-agnostic.

### Internal

- `asStream` / `asWebStream` gained a `{batch:n}` option: `enqueue` buffers
  terminal items and crosses the boundary as one `many(buffer)` chunk per _n_
  items (with a flush at `final` / on `stop`). Adding to the buffer is
  synchronous — only a full batch crossing the boundary can suspend for
  backpressure, so the fast path stays fast.
- A `processInput` pre-step makes **every** function section unbundle a `many()`
  _input_, not just `gen`/`fun` function-lists (which `applyFns` already did).
  This is what keeps batching transparent — downstream functions always receive
  individual items — and makes any function section a safe `many()` consumer.
- `chain()` (both `/node` and `/web`) decides the policy: it batches a section's
  drain only into a `batched()` downstream (or, with `batchOutput`, the chain's
  own output). `/core` has no streams, so the option is a no-op there.

### Tests, docs, benchmark

- New: `tests/{node,web}/test-asStream-batch.js` / `test-asWebStream-batch.js`,
  `tests/{node,web}/test-chain-batch.js` / `test-web-chain-batch.js`,
  `tests/core/test-unbatch.js`, plus a `batched()` marker test in
  `tests/core/test-defs.js`. Counts: Node 366/716, Deno 366/716, Bun 364/714
  (2 pre-existing Bun #31157 skips).
- `bench/bench-batched-drain.js` + `bench/RESULTS.md` capture the baseline-vs-
  batched comparison and the no-regression check against 4.1.0.
- Wiki (`chain()`, `defs`, `utils`, `Home`), `AGENTS.md`, `ARCHITECTURE.md`,
  `llms.txt`, `llms-full.txt` all updated. Two-tier release notes per fleet
  convention.

## 4.1.0 — 2026-05-22

**Minor release.** Web Streams parity across the utility surface. Every
Node-substrate primitive now has a Web counterpart with matching contract;
substrate-agnostic helpers (`dataSource`, stream type guards) are exposed
on every subpath.

### New API

- **`readableWebStreamFrom(iterable | options)`** in
  `src/utils/readableWebStreamFrom.js`. Web Streams counterpart to
  `readableFrom()`. Accepts a plain iterable, async iterable, iterator,
  0-ary function (sync or async), or `{iterable, strategy?}` options
  object. Returns a `ReadableStream`. Per-item backpressure via
  `desiredSize`/`pull()`. Speaks the chain protocol on the producer side
  (returned `none`/`null`/`undefined` is skipped, `stop` terminates,
  `many([...])` fans out, `finalValue(v)` is unwrapped). For the plain
  iterable case the platform's `ReadableStream.from()` is enough; reach
  for `readableWebStreamFrom` when you need function-source,
  promise-resolution, or chain-protocol awareness.

- **`reduceWebStream(reducer, initial) / reduceWebStream(options)`** in
  `src/utils/reduceWebStream.js`. Web Streams counterpart to
  `reduceStream()`. Returns `{writable, result, accumulator}` &mdash;
  write into `writable`, `await result` for the final accumulator
  (resolves on clean close, rejects on `abort` or reducer error), or
  read the running value any time via the `accumulator` getter.
  Reducer is called with `this` bound to the return object so
  `this.accumulator` works inside (parity with `reduceStream`).

- **`parserWebStream(options?)`** in `src/jsonl/parserWebStream.js`.
  Web Streams counterpart to `parserStream`. One-liner over
  `asWebStream(parser({...}))`. Same `reviver` / `ignoreErrors` contract.
  Emitted records are `{key, value}` where `key` is the zero-based input
  line index.

- **`stringerWebStream(options?)`** in
  `src/jsonl/stringerWebStream.js`. Web Streams counterpart to
  `stringerStream`. Implemented as a `TransformStream` because
  `JSON.stringify` is synchronous &mdash; the substrate's `flush()`
  callback handles the suffix/`emptyValue` emit, and there's no value
  in routing terminal text-emission through `applyFns`'s per-chunk
  Promise allocation (stringer sits downstream of user code, not
  between intermediate function stages).

- **`dataSource(fn)` on `/web` and `/core`.** Moved to
  `src/dataSource.js` (substrate-agnostic). Re-exported from all three
  subpath entries (`stream-chain`, `stream-chain/web`,
  `stream-chain/core`) and attached as `chain.dataSource` on each.

- **Node stream type guards in `defs.js`.**
  `isReadableNodeStream`, `isWritableNodeStream`,
  `isDuplexNodeStream` joined the Web guards. Shape-based (no
  `node:stream` import), so callable from any substrate without
  pulling Node Streams into a browser bundle. Closes the symmetry with
  the Web guards (which had been exported since 4.0.0).

### Fixes

- **`parser({ignoreErrors: true})` correctly drops bad lines silently.**
  The wiki documented "all JSON parsing errors are ignored silently",
  but the wrapper was emitting `{key, value: defs.none}` envelopes for
  unparseable lines &mdash; leaking the internal `none` sentinel to
  userland. Fix: `src/jsonl/parser.js` now returns `defs.none` from the
  wrapper when `parseFn` returns `none`, letting `asStream` /
  `asWebStream`'s filter machinery drop the envelope. Both
  `parserStream` and `parserWebStream` inherit the fix through the
  shared `parser()` core.

### Internal

- **Modernization sweep: `options && options.X` &rarr; `options?.X`**
  across the source tree (20 sites, 10 files). For paired fallback
  chains, switched `||` to `??` only after per-site analysis confirmed
  the left-side type was object-or-undefined (`QueuingStrategy`,
  reviver-or-function). For initial-accumulator presence checks
  (`'initial' in options`), kept the explicit `in` operator &mdash;
  `??` would coalesce explicit `null` accumulators to the default,
  losing the semantic distinction.

- **`reduceStream` / `reduceWebStream` cleanup.** Dropped a
  band-aid `'initial' in options && options.initial !== undefined`
  check that worked around a normalization clobber bug. The wrap step
  now only writes `initial` into options when it was actually passed
  positionally, and a clean `'initial' in options` presence check
  stands on its own. Both substrates aligned.

- **Stream type guards consolidated in `defs.js`.** Node guards moved
  from inline definitions in `src/index.js` into `defs.js` alongside
  the Web guards. `src/index.js` now destructures them from the
  `defs` namespace like the Web guards.

- **`dataSource` extracted to its own module.** Was inline in
  `src/index.js`. Now `src/dataSource.js` + `.d.ts`, parallel to
  `gen.js` / `fun.js`.

- **Wiki Node&harr;Web mapping table** added to `wiki/utils.md` and
  `wiki/jsonl.md` headers. `wiki/defs.md` gained a "Stream type
  guards" section covering both substrates.

### Tests

Test count: **322 tests / ~620 asserts on Node** (up from 282 / 562 in
4.0.2). Browser bucket: **176 tests** (up from 137). New suites:

- `tests/web/test-readableWebStreamFrom.js` and
  `tests/web/test-readableWebStreamFrom-lifecycle.js` &mdash; smoke,
  protocol features, backpressure, cancel-halts-pump, error
  propagation.
- `tests/web/test-reduceWebStream.js` &mdash; positional + options
  forms, sync + async reducers, abort, reducer-throws, `this.accumulator`
  Node-parity, live `accumulator` getter.
- `tests/web/test-jsonl-parserWebStream.js` &mdash; smoke, chunked
  multi-byte boundaries, bad-JSON propagation, `ignoreErrors` drops
  bad lines, reviver, roundtrip via stringerWebStream.
- `tests/web/test-jsonl-stringerWebStream.js` and
  `tests/web/test-jsonl-stringerWebStream-lifecycle.js` &mdash; smoke,
  custom-separator edges, abort, cancel, replacer-throws,
  empty-stream-flush.
- `tests/core/test-dataSource.js` &mdash; substrate-agnostic dataSource
  behavior, per-subpath re-export.
- `tests/node/test-jsonl-parserStream.js` &mdash; added `ignoreErrors`
  test that pins the silently-drops-bad-lines contract on the Node side.

All four runtimes green: Node 26 / Bun 1.3.14 / Deno 2.7 / headless
Chromium via `tape-six-playwright`. ts-check + js-check + Prettier
clean.

## 4.0.2 — 2026-05-21

**Patch release.** Restores `fixUtf8Stream()` portability across runtimes
that don't expose `node:string_decoder`.

### Fixes

- **`fixUtf8Stream()` no longer breaks browser consumers.** 4.0.1's
  `import {StringDecoder} from 'node:string_decoder'` at module top crashed
  every browser ESM consumer of a fixUtf8Stream user on load — before any
  test or code ran. The bare `node:` specifier fails resolution in
  browsers, with no try/catch surface above.

  Fix: `src/utils/fixUtf8Stream.js` now defaults to a `TextDecoder`-backed
  factory (WHATWG standard, available in every supported runtime) and, on
  Node specifically, asynchronously upgrades to `StringDecoder` via
  `import('node:string_decoder').then(...)`. Bun and Deno stay on
  `TextDecoder` per benchmark (Bun: roughly tied; Deno's `TextDecoder`
  actually beats its node-compat `StringDecoder`). Runtime detection uses
  the same idiom as [`tape-six`](https://github.com/uhop/tape-six)'s
  `utils/timer.js`.

  No top-level `await` — `tests/node/test-cjs.cjs` (require-of-ESM interop)
  stays green; an earlier TLA shape broke it across Node, Bun, and Deno
  during exploration.

  Decision data: `bench/decoder-stringdecoder-vs-textdecoder.js` (kept
  in-repo). Node 26: `StringDecoder` 2–4× faster on the decoder hot path;
  Bun 1.3.14: wash; Deno 2.7: `TextDecoder` beats `StringDecoder` via
  node-compat.

### New API

- **`whenReady()` named export.** Returns a `Promise<void>` that resolves
  when the Node-side upgrade has landed (or immediately on non-Node).
  Optional — `fixUtf8Stream()` always works; the dispatcher reads the
  current implementation at call time, so streams composed before the
  upgrade get the `TextDecoder` stage (correct, small overhead) and
  streams composed after get the `StringDecoder` stage. `await whenReady()`
  before composition guarantees the Node fast path from the first call.

### Types

`src/utils/fixUtf8Stream.d.ts` now types the chunk parameter as
`string | Uint8Array | typeof none` (was `string | Buffer | typeof none`).
On Node, `Buffer` extends `Uint8Array`, so existing Node consumers still
type-check. The `/// <reference types="node" />` directive is gone — the
file no longer depends on Node-only types.

## 4.0.1 — 2026-05-20

**Patch release.** Two cross-runtime compatibility fixes surfaced during a
multi-runtime verification pass (Node 26, Bun 1.3.14, Deno 2.7, headless
Chromium via [tape-six-playwright](https://www.npmjs.com/package/tape-six-playwright)).

### Fixes

- **`asWebStream()` crash on Bun ≤1.3.14.** `src/asWebStream.js` listens to
  `controller.signal` inside the `WritableStream` sink's `start(controller)`
  callback to wake a backpressured write when the writer aborts — without
  it, an aborted writer with a pending drain would deadlock. The signal is
  per WHATWG Streams §4.5.2 and works on Node 26 and Deno 2.7, but Bun
  1.3.14's `WritableStreamDefaultController` returns `undefined` for
  `.signal`, causing every `asWebStream` instantiation on Bun to throw
  `TypeError: undefined is not an object (evaluating 'controller.signal.addEventListener')`.

  Fix: optional-chained the listener (`controller.signal?.addEventListener(...)`).
  Bun loses the abort-wakeup safety net until upstream lands the fix — a
  consumer that aborts a writer with a pending backpressured write would
  deadlock, rare in practice. Normal write/close/cancel paths are unaffected.

  Upstream fix in flight: [oven-sh/bun#31156](https://github.com/oven-sh/bun/issues/31156)
  / [PR #31157](https://github.com/oven-sh/bun/pull/31157). The PR cites
  stream-chain v4 by name as the motivating downstream case and includes a
  regression test labeled "unblocks a pending `write()` from an abort listener
  — the stream-chain v4 use case." When the PR ships in Bun 1.3.15+, the
  optional chaining becomes a no-op and the abort-wakeup safety net is
  restored across all four runtimes.

- **`fixUtf8Stream()` bare `string_decoder` import.** `src/utils/fixUtf8Stream.js`
  did `import {StringDecoder} from 'string_decoder'`. Node and Bun resolve
  this to the built-in fine, but Deno requires the explicit `node:` prefix
  for any built-in module import (`TypeError: Import "string_decoder" not a
dependency`). Fix: `import {StringDecoder} from 'node:string_decoder'`.
  ESM hygiene anyway — the bare specifier has been deprecated in favor of
  `node:` prefixes since Node 16.

### Internal — test suite reorganization

The test directory is now organized by execution environment, mirroring
[`tape-six`'s configuration schema](https://github.com/uhop/tape-six/blob/master/TESTING.md#configuring-test-discovery):

- `tests/core/` — substrate-agnostic tests (use the `runChain(transducers, input)`
  helper from `tests/web-helpers.js`, which drives a `/web` chain internally).
  Runs in browser AND CLI.
- `tests/web/` — Web Streams substrate. Runs in browser AND CLI.
- `tests/node/` — Node Streams substrate. Runs only in CLI.

Configured via `tape6.tests` (core + web) and `tape6.cli` (node) in
`package.json`. The split lets the same test set drive Node 26, Bun 1.3.14,
Deno 2.7, and headless Chromium without per-runtime patterns in the npm
scripts.

### New: browser testing via `tape-six-playwright`

`npm run test:browser` drives headless Chromium through
[tape-six-playwright](https://www.npmjs.com/package/tape-six-playwright),
auto-starting `tape6-server` on port `55555` (env-overridable to avoid the
default `3000` collision). Runs the browser-safe subset: 113 tests / 166
asserts covering `asWebStream`, `/web` chain, `webStreamPuller`, and `defs`
in a real browser engine.

Two Bun-specific feature-probe skips were added in this release —
`tests/web/test-asWebStream-lifecycle.js` and `tests/web/test-webStreamPuller.js`
each detect the relevant Bun spec gaps at test start and `t.skipTest(...)`
rather than failing. They auto-unskip when Bun ships the matching fixes,
reported as `skipped: 2` in `npm run test:bun` output for visibility.

### Verification

All four runtimes green:

| Runtime            | tests / asserts | Status                                 |
| ------------------ | --------------- | -------------------------------------- |
| Node 26            | 258 / 534       | all pass                               |
| Bun 1.3.14         | 258 / 532       | all pass (2 skipped via feature-probe) |
| Deno 2.7           | 258 / 534       | all pass                               |
| Browser (Chromium) | 113 / 166       | all pass                               |

Also covers Ubuntu 26.04: Playwright's manifest stops at ubuntu24.04, so
the `npm install` postinstall fails to download Chromium on fresh 26.04.
Workaround documented in `AGENTS.md`: `npm install --ignore-scripts` then
`PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64 npx playwright install
chromium`. Install-time only; runtime needs no env.

## 4.0.0 — 2026-05-20

**Major release.** Substantial substrate and API expansion; small but breaking
adjustments for CJS callers and existing consumers. See the dedicated
[Migration guide](./Migration-V3-to-V4) for a step-by-step upgrade walkthrough.

### Breaking changes

- **ESM-only distribution.** The package is `"type": "module"`. The 3.x
  fallback that exposed `chain` as a callable from `require('stream-chain')`
  is gone — CJS callers now destructure: `const {chain} = require('stream-chain')`.
  Was the only required source change for most callers.
- **Node 22+ floor.** Drops Node 16, 18, 20. Current supported majors are
  22, 24, 26 (latest minor of each).
- **Per-item backpressure semantic shift.** When a function returns
  `many(...)` or a generator yields multiple values, the runtime now awaits
  the drain signal between every push. Queue stays at `hwm + 1` regardless
  of expansion factor. Cost: ~40% throughput hit on synchronous-heavy
  pipelines (the `applyFns` path is now `async` end-to-end). Benefit:
  bounded memory under unbounded expansion. No source change needed.
- **Generators-yield-plain convention.** Generators (sync `function*` and
  async `async function*`) must yield plain values only — not `none`,
  `stop`, `many(...)`, or `finalValue(...)`. 3.x was inconsistent about
  handling these from generator output; 4.x is explicit that the behavior
  is undefined.

### Subpath split: `/node`, `/web`, `/core`

The default `stream-chain` entry resolves to `stream-chain/node` (the
canonical Node Streams runtime). Two new substrate-specific subpaths:

- **`stream-chain/web`** — a native Web Streams chain. Returns
  `{readable, writable}` pairs built on `ReadableStream` /
  `WritableStream`. No `node:stream` interop layer — browser-safe and
  works in any environment with the Web Streams substrate.
- **`stream-chain/core`** — substrate-free composition. Returns a
  callable async-iterable factory: `(input?) => AsyncGenerator<R>`.
  Useful for `gen()`/`fun()` composition without dragging in either
  substrate.

Existing 3.x code keeps working without source changes — the split is
purely additive.

### New: `asWebStream(fn[, options])`

Web Streams counterpart to `asStream()`. Returns a native
`{readable, writable}` duplex pair (NOT a `TransformStream` — its
`transform()` callback can't suspend mid-call for per-item drain).
Per-item backpressure via a custom `pull()` callback that wakes a
pending-drain Promise. Options accept Web Streams' standard
`QueuingStrategy` shape: `{strategy?, readableStrategy?, writableStrategy?}`.
Lifecycle matches `TransformStream`: `reader.cancel(reason)` propagates
to the writable as an error; `writer.abort(reason)` errors both sides
and unblocks pending backpressure; user-function errors propagate to
both sides. See [asWebStream()](./asWebStream).

### Web Streams type guards in `defs.js`

`isReadableWebStream`, `isWritableWebStream`, `isDuplexWebStream`
consolidated into `stream-chain/defs.js` as the single canonical source.
Re-exported from `stream-chain` (and `chain.X`) and `stream-chain/web`.

### New utilities: `makeStreamPuller` / `makeWebStreamPuller`

`makeStreamPuller(readable)` wraps a Node `Readable` as a non-destructive
async iterator (thin facade over `readable.iterator({destroyOnReturn:
false})`). Preserves the original `'error'` value (no `AbortError`
wrapping), synthesizes `Error('Premature close')` on destroy-without-end,
and breaks out of `for await` without destroying the source.

`makeWebStreamPuller(readable)` wraps a Web `ReadableStream` similarly
(built on `stream[Symbol.asyncIterator]({preventCancel: true})`) plus a
`cancel(reason)` extension method — the iterator-protocol `return()`
can't carry a cancel reason cleanly.

Both intended for downstream consumers (stream-join, stream-sorting)
that need original-error preservation. Both implement `[Symbol.asyncIterator]`
directly so `for await` works without ceremony. Live at
`stream-chain/utils/streamPuller.js` and `stream-chain/utils/webStreamPuller.js`.
See [makeStreamPuller()](./streamPuller) and [makeWebStreamPuller()](./webStreamPuller).

### Lifecycle bug fixes in `asStream` / `asWebStream`

Five distinct issues found and fixed during the post-merge cleanup pass.
Each ships with regression tests in `tests/test-asStream-lifecycle.js` and
`tests/test-asWebStream-lifecycle.js` (257 / 534 asserts total, up from
237 / 513 in 3.6.3):

- **asWebStream `writer.abort()` deadlock** when a sink write was awaiting
  backpressure. Spec serializes sink callbacks, so the `abort` sink
  couldn't fire to unblock the pending drain. Fix: listen to
  `controller.signal` in `start()` (the signal aborts before sink
  callbacks settle).
- **asWebStream `reader.cancel()` left writes silently failing.** Should
  match TransformStream: propagate the cancel reason to the writable as
  an error so the producer learns. As a side effect, mid-chain errors
  in `/web` chains now reach the producer.
- **asWebStream double-close on the readable controller after cancel.**
  Idempotent `closeReadable` / `errorReadable` helpers introduced.
- **asWebStream user-function errors weren't propagating to the readable.**
  Downstream `pipeTo`'d stages would hang waiting for input. Fix:
  `errorReadable(error)` in `write` / `close` sink catch blocks before
  rethrowing.
- **asStream `stream.destroy()` deadlock** while in-flight `_write` was
  awaiting `paused`. Node doesn't signal in-flight writes either. Fix:
  custom `destroy(err, callback)` sink in the Duplex options that calls
  `resume()`.

### Internal: type-guard + helper consolidation

- `isNodeStream` defensive helper in `src/index.js` removed — no longer
  needed once web-stream guards drop the `!isNodeStream` check (Node and
  Web streams have non-overlapping method sets).
- `asStream.js` and `asWebStream.js` simplified: dropped the inline
  "is plain value" fast-path (sync-when-possible `processValue` covers
  it), dropped duplicated stop-handler boilerplate, hoisted helpers
  (`unblockDrain`, `closeReadable`, `errorReadable`, `absorbStop`).
  Net: `asStream.js` 271 → 248 lines, `asWebStream.js` 302 → 282 lines.
- `Many`-array iteration in the slow path no longer allocates an array
  iterator — walks the values directly with promise-chaining only when
  needed.

### Test infrastructure

- Tests renamed from `.mjs` / `.mts` to `.js` / `.ts` (the package is
  now `"type": "module"`, so the explicit extensions are redundant).
- New lifecycle test files: `tests/test-asStream-lifecycle.js`,
  `tests/test-asWebStream-lifecycle.js`, `tests/test-streamPuller.js`,
  `tests/test-webStreamPuller.js`.

### Documentation

- New wiki pages: [asWebStream](./asWebStream),
  [makeStreamPuller](./streamPuller),
  [makeWebStreamPuller](./webStreamPuller),
  [Migration-V3-to-V4](./Migration-V3-to-V4).
- Existing pages updated for 4.x: [Home](./Home) (4.x banner, subpath
  section), [chain()](<./chain()>), [asStream()](./asStream),
  [defs](./defs) (generator-yields-plain convention),
  [highWaterMark](./highWaterMark), [utils](./utils),
  [fun()](./fun) (rewritten with memory-caveat + history rationale).
- AI-facing docs (`AGENTS.md`, `ARCHITECTURE.md`, `llms.txt`,
  `llms-full.txt`) fully rewritten for 4.x.

### Conventions captured for the fleet

- Generators yield plain values — documented in
  [wiki/defs.md § Convention](./defs#convention-generators-yield-plain-values).
- If a module declares `export default X`, it must also declare
  `export {X}` for the same value. Fleet-wide rule, documented as
  `topics/esm-default-export-with-named-mirror` and slice 17 of the
  `fleet-conventions-bundle`.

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
