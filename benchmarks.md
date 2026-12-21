<!-- markdownlint-disable first-line-heading -->

Benchmarks measure the per-value overhead of different pipeline abstractions and the cost of cross-runtime substrate choices. They use [nano-benchmark](https://www.npmjs.com/package/nano-benchmark).

# Running benchmarks

Specify a benchmark file to run:

```bash
npm run bench -- bench/<name>.js
# or directly:
npx nano-bench bench/<name>.js
```

# Benchmark files

## Pipeline abstractions

### `bench/gen-fun-stream.js`

Compares three ways to run the same pipeline of synchronous functions:

- **gen** &mdash; `gen()` async generator, consumed with `for await`.
- **fun** &mdash; `fun()` function, result unwrapped with `getManyValues()`.
- **stream** &mdash; `chain()` with `asStream(gen(...))`, consumed as a Node stream.

Main benchmark for the relative overhead of each abstraction.

### `bench/gen-fun.js`

Head-to-head `gen()` vs `fun()` without stream machinery. Isolates the cost of the async generator protocol (`for await`) vs a direct function call.

### `bench/gen-opt.js`

Tests function-list inlining in `gen()`: flat list vs nested-and-inlined vs nested-with-`clearFunctionList()`. The first two should match; the third shows the cost of _not_ inlining.

### `bench/fun-opt.js`

Same structure as `gen-opt.js` but for `fun()` &mdash; nested function-list inlining.

## Chain shapes

### `bench/chain-1-stage.js`

1-stage chain comparison &mdash; `/node` vs `/web`. Both chains have shape `[source-generator, ...5 fns]`; flattening + grouping collapses everything into a single `asStream(gen(...))` / `asWebStream(gen(...))` stage.

### `bench/chain-2-stage.js`

2-stage chain: same workload as `chain-1-stage.js` but the second stage is explicitly wrapped, so `chain()`'s `groupFunctions` keeps them separate. Measures the cost of an extra substrate boundary.

### `bench/core-chain.js`

`/core` chain vs the underlying `gen()` called directly with the same fn-list. Isolates the cost of `/core`'s outer `for await (v of input) yield* g(v)` loop over a one-shot `g(value)` drive.

## Substrate primitives

### `bench/raw-streams.js`

Minimal substrate comparison using the lower-level Duplex primitives the project itself uses (Node `Duplex` vs Web `{readable, writable}` pair). No `Transform` / `TransformStream`. Establishes the substrate floor independent of any project code.

### `bench/raw-streams-burst.js`

Burst-enqueue variant of `raw-streams.js`. Tests whether the Web/Node throughput gap reproduces without `asWebStream` involved.

### `bench/decoder-stringdecoder-vs-textdecoder.js`

Compares Node's `StringDecoder` against the WHATWG `TextDecoder` on the hot path inside `fixUtf8Stream` &mdash; per-chunk streamed decode with a final flush. Provides the data behind the Node-only fast-path upgrade in `src/utils/fixUtf8Stream.js`.

## JSONL file-edge

### `bench/jsonl-file.js`

`parseFile` / `stringerToFile` (gen-based, file I/O fused into the pipeline) vs the legacy `fs.createReadStream + parserStream` and `chain + stringerStream + createWriteStream` arrangement. Three meaningful shapes:

- **`parse:`** &mdash; drain every record to an external `for await` / `Writable`. Dominated by the per-token gen async-bridge cost; the Node-streams variant wins because its `Writable` runs inside Node's native machinery.
- **`parse-work:`** &mdash; same work but the accumulator lives _inside_ the pipeline as a reducer stage. No external token consumer; the gen-fused executor wins because the bridge sees no traffic.
- **`roundtrip:`** &mdash; read, pass through, write back. The streams variant pays per-chunk Transform/Writable boundary overhead at each stage; `parseFile + stringerToFile` compose into one fused executor with the file handles as the only I/O edges.

Fixture: 50k JSONL rows (~6 MB) generated to a per-process tmpdir at module load.

## JSONL line splitting

### `bench/jsonl-long-line.js`

A scaling check for the JSONL parser's line splitter: one long line of 1, 4, and 16 MB, fed in 16 KB chunks, and a control of 16 MB in 100-byte lines. The time must grow linearly with the size of the line. A 16&times; step for each 4&times; step in size means an incomplete line is scanned again from its start on every chunk. Run it with `npx nano-bench-io bench/jsonl-long-line.js` and read the ratios.

## Executor & exec-prototype

### `bench/json-exec/`

Subfolder holding the prototype + comparison harness for the sync-when-possible `exec` executor that became `src/exec.js` in 4.1.1. Includes a copy of `asStream` and `asWebStream` rewired to use a prototype `exec`, plus head-to-head benches against the real ones. See `bench/json-exec/RESULTS.md` for the numbers and the design background in the vault. Sub-files:

- `node.js` / `web.js` &mdash; Node-streams vs Web-streams paths with the prototype.
- `node-src.js` / `node-async.js` / `core.js` / `core-fun.js` &mdash; source-shape and core-substrate variants.
- `asStream-exec.js` / `asStream-src.js` / `asWebStream-exec.js` &mdash; bench-only copies of the substrate adapters running the prototype.
- `exec.js` &mdash; the prototype executor itself.
- `gen-bridge.js` / `gen-via-exec.js` &mdash; the push&rarr;pull bridge candidates that became the shipped `gen()`.
- `nextmany-eager-vs-resumable.js` &mdash; eager vs resumable `nextMany` allocation comparison (the bug behind the 4.1.1 O(n)&rarr;O(1) fix).
- `push-ic.js` &mdash; megamorphic-push inline-cache probe (confirmed no penalty for shared `next` with multiple consumer push fns).
- `correctness/` &mdash; bounded-allocation regression gate (`bounded-alloc.js`).

# What the abstraction benchmarks use

The pipeline-abstraction and chain-shape benches use a fixed list of simple synchronous arithmetic functions:

```js
const fns = [x => x - 2, x => x + 1, x => 2 * x, x => x + 2, x => x >> 1];
```

This isolates framework overhead from application logic. Each benchmark iteration processes many values through the pipeline and accumulates a checksum to prevent dead-code elimination.
