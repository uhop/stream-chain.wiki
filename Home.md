<!-- markdownlint-disable first-line-heading -->

**This is the home of the 4.x version.** Upgrading from 3.x? See the [Migration guide](./Migration-V3-to-V4). The home for 2.x can be found [here](V2-@-Home).

# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/stream-chain.svg
[npm-url]: https://npmjs.org/package/stream-chain
[node-ci-img]: https://github.com/uhop/stream-chain/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-chain/actions/workflows/tests.yml

# About

`stream-chain` bridges JavaScript functions with streams efficiently. It creates a chain of streams out of regular functions, asynchronous functions, generators, and existing streams, while properly handling [backpressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams). The resulting chain is represented as a [Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex) stream, which can be combined with other streams in the usual way.

Its purpose is to simplify creating powerful object-processing pipelines. It eliminates a boilerplate helping to concentrate on the functionality without losing the performance.

`stream-chain` is a lightweight, no-dependencies micro-package. It is distributed under New BSD license.

# Why?

Making processing pipelines appears to be easy: just chain functions one after another, and we are done. Real life pipelines filter objects out and/or produce more objects out of a few ones. On top of that, we have to deal with asynchronous operations, while processing or producing data: networking, databases, files, user responses, and so on. An unequal number of values per stage and unequal throughput of stages introduced problems like [backpressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams), which requires algorithms implemented by [streams](https://nodejs.org/api/stream.html).

While many API improvements were made to make streams easy to use, in reality, a lot of boilerplate is required when creating a pipeline. `stream-chain` eliminates many of them helping to keep your programs uncluttered and beautiful.

# Search

🔍 **[Search the wiki](https://github.com/search?q=repo%3Auhop%2Fstream-chain&type=wikis)** &mdash; full-text search over every page (titles and body text).

> The link opens GitHub's search with the box already filled in as `repo:uhop/stream-chain` and the **Wikis** tab selected. Type your terms _after_ the existing text &mdash; e.g. `repo:uhop/stream-chain webStreamPuller`. **Keep the `repo:uhop/stream-chain` part** &mdash; it scopes the search to this wiki; deleting it searches all of GitHub instead. Search is case-insensitive; wrap multi-word phrases in quotes (`"async iterable"`). A GitHub wiki can't host an in-page search box, so this is the native way to search.

# Documentation

- [Intro by examples](./Intro) &mdash; see what it can do!
- [chain()](<./chain()>) &mdash; the heart of the package (imported as `stream-chain`).
- [Migration from 3.x to 4.x](./Migration-V3-to-V4) &mdash; what changed; how to upgrade.
- Subpaths:
  - `stream-chain` / `stream-chain/node` &mdash; canonical Node Streams chain (default).
  - `stream-chain/web` &mdash; native Web Streams chain. Browser-safe.
  - `stream-chain/core` &mdash; substrate-free async-iterable chain. No `node:stream`, no Web Streams.
- Transducers:
  - [gen()](./gen) &mdash; creates an asynchronous generator from a list of functions. The safe default for unbounded pipelines.
  - [fun()](./fun) &mdash; creates an asynchronous function from a list of functions. Collects all outputs into a `Many` per input &mdash; memory scales with output size. Requires an explicit import (`stream-chain/fun.js` or via `/web` / `/core`); intentionally not on the default `stream-chain` export.
- Adapters:
  - [asStream()](./asStream) &mdash; wraps a function as a Node `Duplex`.
  - [asWebStream()](./asWebStream) &mdash; wraps a function as a Web Streams `{readable, writable}` pair.
- Various useful helpers:
  - Slicing utilities:
    - [take()](./utils#utilstakejs) &mdash; takes only a specified number of items from the stream.
    - [takeWhile()](./utils#utilstakewhilejs) &mdash; takes items while a condition is true.
    - [takeWithSkip()](./utils#utilstakewithskipjs) &mdash; skips, then takes a specified number of items.
    - [skip()](./utils#utilsskipjs) &mdash; skips a specified number of items.
    - [skipWhile()](./utils#utilsskipwhilejs) &mdash; skips items while a condition is true.
  - Fold AKA reduce:
    - [fold()](./utils#utilsfoldjs) &mdash; accumulates items using a supplied reducer function until its stream is finished, then produces a result.
    - [reduce()](./utils#utilsreducejs) &mdash; an alias for [fold()](./utils#utilsfoldjs).
    - [reduceStream()](./utils#utilsreducestreamjs) &mdash; reduce as a Node `Writable`; current accumulator on `.accumulator`.
    - [reduceWebStream()](./utils#utilsreducewebstreamjs) &mdash; reduce as a Web `WritableStream`; final value via `result` promise, live value via `.accumulator` getter.
    - [scan()](./utils#utilsscanjs) &mdash; updates an accumulator with each item and passes the current value of the accumulator. It is a companion to [fold()](./utils#utilsfoldjs).
  - Stream adapters:
    - [readableFrom()](./utils#utilsreadablefromjs) &mdash; converts an iterable/iterator into a Node `Readable`.
    - [readableWebStreamFrom()](./utils#utilsreadablewebstreamfromjs) &mdash; converts an iterable/iterator into a Web `ReadableStream`.
    - [makeStreamPuller()](./streamPuller) &mdash; wraps a Node `Readable` as a non-destructive async iterator.
    - [makeWebStreamPuller()](./webStreamPuller) &mdash; wraps a Web `ReadableStream` as a non-destructive async iterator with `cancel(reason)` extension.
  - Stream helpers:
    - [fixUtf8Stream()](./utils#utilsfixutf8streamjs) &mdash; makes sure that chunks don't break
      multi-byte UTF-8 characters by repartitioning them.
    - [lines()](./utils#utilslinesjs) &mdash; emits lines from a stream of bytes line by line.
    - [batch()](./utils#utilsbatchjs) &mdash; groups items into batches.
  - Driving gen pipelines:
    - [pipe()](./utils#utilspipejs) &mdash; one-shot single-value driver that runs the chain on a value and then flushes with `none` (so flushable sinks close their handles).
    - [drain()](./utils#utilsdrainjs) &mdash; awaits an async iterable and returns its last yielded value.
  - Block I/O (Node-only):
    - [asyncBlockReader()](./utils#utilsasyncblockreaderjs) &mdash; `(options) => (path) async-yields UTF-8 string blocks` via `fs/promises.open` + `StringDecoder`.
    - [asyncBlockWriter()](./utils#utilsasyncblockwriterjs) &mdash; flushable file-block sink that buffers and writes fixed-size blocks, closing the handle on flush.
  - JSONL support &mdash; see [jsonl](./jsonl):
    - `parser()` (substrate-free), `parserStream()` (Node), `parserWebStream()` (Web). Optional `errorIndicator` for per-line error substitution; raw `jsonlParser` (per-line factory, no input front).
    - `stringer()` (function-pipeline), `stringerStream()` (Node), `stringerWebStream()` (Web).
    - File-edge composites for local files (Node-only): `parseFile()`, `stringerToFile()` &mdash; recommended over the `fs.createReadStream + parserStream` / `stringerStream + fs.createWriteStream` patterns for round-trip workloads.
  - [Typed streams](./typed-streams) &mdash; TypeScript helpers for working with typed streams.
  - Stream type guards &mdash; see [defs § Stream type guards](./defs#stream-type-guards) for `isReadable/Writable/Duplex` predicates on both substrates.
- [Benchmarks](./benchmarks) &mdash; how to run benchmarks and what they measure.
