<!-- markdownlint-disable first-line-heading -->

# Migrating from 3.x to 4.x

`stream-chain` 4.x is a substantial upgrade: ESM-only distribution, subpath split for Node Streams vs Web Streams, first-class Web Streams support, per-item backpressure throughout. Most code keeps working unchanged; the breaking changes are listed up front.

Skim the **Breaking changes** section, fix the few patterns it lists, then dip into the rest for the new features you may want to adopt.

## Breaking changes

### 1. CJS users: destructure the import

The package is now ESM-only (`"type": "module"`). The 3.x fallback that exposed `chain` as a callable from `require('stream-chain')` is gone. CJS callers now destructure:

```js
// 3.x and earlier
const chain = require('stream-chain');

// 4.x
const {chain} = require('stream-chain');
```

ESM imports are unchanged:

```js
import chain from 'stream-chain';
```

The bare-`require`-returns-the-function fallback that 3.x supported is gone &mdash; that's the only required source change for CJS callers.

### 2. Node version floor: 22

Drops Node 16, 18, 20. Current supported majors are **22, 24, 26** (latest minor of each).

### 3. Subpath split: `/node`, `/web`, `/core`

The default `stream-chain` entry now resolves to `stream-chain/node` (the canonical Node Streams runtime). Two new substrate-specific subpaths:

- **`stream-chain/web`** &mdash; chain built on Web Streams (`ReadableStream` / `WritableStream` / `{readable, writable}` duplex pairs). Browser-safe (no `node:stream` dependency).
- **`stream-chain/core`** &mdash; minimal substrate, no streams at all. Returns an async-iterable factory. Use when you want `gen()`/`fun()` composition without dragging in either substrate.

Existing 3.x code doesn't need to change &mdash; `import chain from 'stream-chain'` still works and behaves like 3.x. The split is purely additive; you opt in by importing from `stream-chain/web` or `stream-chain/core` when you want a different substrate.

### 4. Per-item backpressure semantic shift

In 3.x, when a function in the chain returned `many(...)` or a generator yielded many values, the runtime pushed all of them downstream and only checked backpressure **once at the end**. This meant a single input chunk producing N output values could swell the internal queue to ~N items regardless of `highWaterMark` &mdash; fine for small N, problematic for unbounded expansions.

4.x suspends at a push that backpressures, so the internal queue stays at `hwm + 1` regardless of N. It does this through a sync-when-possible, value-or-promise executor: synchronous stages still run synchronously, and the pipeline goes async only at a push that actually backpressures (or a genuinely async stage). Benefit: bounded memory under unbounded expansion, without a blanket per-item async penalty.

**No source change needed** &mdash; the bounded-queue behavior is automatic. (Earlier 4.x releases implemented this with an always-`async` executor that did cost throughput on synchronous-heavy pipelines; the current sync-when-possible executor removes that cost while keeping the same memory guarantee.)

### 5. Special values in generators

From a generator (`function*` or `async function*`), don't yield `none` or `many(...)` &mdash; there's no point, a generator says both natively. `stop` and `finalValue(...)` _are_ supported (they do what a plain generator cannot); after issuing one, `return`. See [defs](./defs#special-values-in-generators) for the full rule.

In practice:

- `yield none` &rarr; unnecessary; just don't yield (use `if (cond) continue;`).
- `yield many([a, b, c])` &rarr; unnecessary; `yield a; yield b; yield c;` (or `yield* [a, b, c]`).
- `yield stop` &rarr; **supported** &mdash; terminates the whole pipeline (use `return;` instead to end only this generator).
- `yield finalValue(x)` &rarr; **supported** &mdash; emits `x` and skips the segment's remaining functions; follow it with `return;`.

## New features

### `asWebStream()` &mdash; wrap a function as a Web Streams duplex pair

The Web Streams counterpart to [`asStream()`](./asStream). Returns `{readable, writable}` &mdash; not a `TransformStream`, because `TransformStream.transform()` can't suspend mid-call for the per-item backpressure pattern.

```js
import asWebStream from 'stream-chain/asWebStream.js';

const {readable, writable} = asWebStream(x => x * x);
```

Available from the top level (`stream-chain` / `stream-chain/node`) and via the dedicated `stream-chain/web` chain. See [`asWebStream()`](./asWebStream).

### Web Streams support throughout `chain()`

3.x had a `stream-chain/web` subpath that wrapped Web Streams via Node's `Readable.fromWeb()` / `Writable.fromWeb()`. 4.x's `stream-chain/web` is a **native Web Streams chain** &mdash; no Node Stream interop layer, browser-safe, runs on any environment with `ReadableStream` / `WritableStream` (modern Node, Bun, Deno, browsers).

```js
import chain from 'stream-chain/web';

const c = chain([x => x * 2, x => x + 1]);
// c.readable, c.writable are native Web Streams objects
```

### `stream-chain/core` &mdash; substrate-free composition

For when you want `gen()`/`fun()` composition without dragging in either substrate. Returns a callable async-iterable factory:

```js
import chain from 'stream-chain/core';

const pipe = chain([x => x * 2, x => x + 1]);
for await (const v of pipe([1, 2, 3])) console.log(v);
// 3, 5, 7
```

### `makeStreamPuller()` and `makeWebStreamPuller()`

Async-iterator wrappers around Node `Readable` and Web `ReadableStream`, designed for downstream consumers (`stream-join`, `stream-sorting`) that need original-error preservation and the ability to break iteration without destroying the source.

```js
import makeStreamPuller from 'stream-chain/utils/streamPuller.js';
import makeWebStreamPuller from 'stream-chain/utils/webStreamPuller.js';
```

See [`makeStreamPuller()`](./streamPuller) and [`makeWebStreamPuller()`](./webStreamPuller).

### Web Streams type guards in `defs`

`isReadableWebStream`, `isWritableWebStream`, `isDuplexWebStream` are now exported from `stream-chain/defs.js` (canonical source) and re-exported from `stream-chain` and `stream-chain/web`. Use them when you need to distinguish Web Stream objects from Node streams at runtime:

```js
import {isReadableWebStream} from 'stream-chain/defs.js';
// or from the package root: import {isReadableWebStream} from 'stream-chain';
```

### `highWaterMark` is configurable on `asStream`/`asWebStream`

Pass `options` through to control the underlying stream's queuing strategy. See [`highWaterMark`](./highWaterMark) for the cross-substrate background.

## `fun()` requires an explicit import (unchanged from 3.x, worth re-stating)

`fun()` has always required an explicit import from `stream-chain/fun.js` &mdash; it's never been on the default `stream-chain` entry, in 2.x or 3.x. 4.x preserves that, and the new `/web` and `/core` subpath chains attach it to their respective `chain` factories (so `import chain from 'stream-chain/web'` gives you `chain.fun`), while the default / `/node` entry continues to omit it.

If you're upgrading and wondering where `fun()` lives:

```js
import fun from 'stream-chain/fun.js';
```

(`/web` and `/core` also attach it as `chain.fun` since their chain-of-chains uses it internally &mdash; but the direct import above is the shortest form.)

The reason it's not on the default entry: `fun()` collects the entire output for a single input into one `Many` before returning, so its memory footprint scales with output-per-input. For pipelines that produce unbounded values from a single input, this is a memory leak waiting to happen. `gen()` is the safer default &mdash; it yields outputs one at a time and never accumulates.

The explicit-import requirement is friction by design &mdash; it makes you think about the output-size profile before reaching for `fun()`. Use `fun()` when output-per-input is bounded and small, or when you specifically want a function-valued (not generator-valued) composition.

## Unchanged behavior

The following 3.x patterns continue to work as-is in 4.x:

- `chain([fns, streams, ...])` &mdash; the main composition API.
- `gen(...)` / `fun(...)` &mdash; function-list compositors.
- All `defs` symbols: `none`, `stop`, `Stop`, `many`, `finalValue`, `flushable`, `setFunctionList`, etc.
- `chain.asStream`, `chain.gen` override hooks &mdash; still respected internally for monkey-patching.
- All `utils/` modules: `batch`, `fold`, `lines`, `take*`, `skip*`, `scan`, `reduce*`, `fixUtf8Stream`, `readableFrom`.
- Existing tests / typings tests: only the CJS-destructure pattern needs updating; the API surface is otherwise stable.

## Cheat sheet

| 3.x                                                                | 4.x equivalent                                                                                      |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `const chain = require('stream-chain')`                            | `const {chain} = require('stream-chain')`                                                           |
| `import chain from 'stream-chain'`                                 | `import chain from 'stream-chain'` (unchanged)                                                      |
| Node 16/18/20 supported                                            | Node 22/24/26 only                                                                                  |
| `many([a, b, c])` pushed all at once                               | Per-item drain between each push (automatic)                                                        |
| Generator yielded `none`/`stop`/`many(...)` were sometimes honored | Don't yield `none`/`many(...)` from a generator (pointless); `stop`/`finalValue(...)` are supported |
| Web Streams via `Readable.fromWeb()` interop                       | Native Web Streams chain at `stream-chain/web`                                                      |
| (no equivalent)                                                    | `asWebStream(fn[, options])`                                                                        |
| (no equivalent)                                                    | `stream-chain/core` substrate-free chain                                                            |
| (no equivalent)                                                    | `makeStreamPuller(readable)` / `makeWebStreamPuller(readable)`                                      |

## See also

- [Release notes](./Release-notes) &mdash; full version history.
- [chain()](<./chain()>) &mdash; main API.
- [asStream()](./asStream) &mdash; Node Streams adapter (unchanged from 3.x).
- [asWebStream()](./asWebStream) &mdash; new in 4.x.
- [defs](./defs) &mdash; special values + the new generator convention.
- [highWaterMark](./highWaterMark) &mdash; backpressure tuning.
