# stream-chain

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

**This is the home of the 4.x version.** Upgrading from 3.x? See the [Migration guide](./Migration-V3-to-V4). The home for 2.x is [here](V2-@-Home).

[npm-img]: https://img.shields.io/npm/v/stream-chain.svg
[npm-url]: https://npmjs.org/package/stream-chain
[node-ci-img]: https://github.com/uhop/stream-chain/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-chain/actions/workflows/tests.yml

`stream-chain` builds object-processing pipelines from plain functions, generators, and existing streams &mdash; handling [backpressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams) for you &mdash; on Node streams, Web streams, or neither. This page routes you to the right doc; for the 30-second pitch, see the [README](https://github.com/uhop/stream-chain#readme).

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/stream-chain)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fstream-chain&type=wikis).

# Start here

New to `stream-chain`? Read in this order, then dip into the reference sections below:

1. [Concepts](./Concepts) &mdash; the model (one input &rarr; zero-to-many outputs), why streams, and how performance shaped the design.
2. [Intro by examples](./Intro) &mdash; those concepts as runnable pipelines; the quickest way to see how it feels.
3. [Performance](./Performance) &mdash; once it works, how to keep it fast and how to package reusable components.

For short solutions to common tasks, such as processing a fetched response, parsing Server-Sent Events, or feeding a custom stream into a chain, see [Recipes](./Recipes).

# API

- [chain()](<./chain()>) &mdash; the heart of the package (imported as `stream-chain`). Choose a substrate by import path:
  - `stream-chain` / `stream-chain/node` &mdash; Node streams (default).
  - `stream-chain/web` &mdash; native Web streams; browser-safe.
  - `stream-chain/core` &mdash; substrate-free async iterables; the leanest option.
- **Transducers** &mdash; compose functions into one fused stage:
  - [gen()](./gen) &mdash; async generator; the memory-flat default.
  - [fun()](./fun) &mdash; function returning a batch; faster on sync pipelines, but holds outputs in memory (explicit import).
- **Adapters** &mdash; wrap a function as a standalone stream:
  - [asStream()](./asStream) &mdash; Node `Duplex`.
  - [asWebStream()](./asWebStream) &mdash; Web `{readable, writable}` pair.
- [defs](./defs) &mdash; the special values (`none`, `stop`, `many`, `finalValue`, flushable) and stream type guards.

# I/O and utilities

- [JSONL](./jsonl) &mdash; batteries-included object I/O: parser / stringer for both substrates, plus the fused `parseFile` / `stringerToFile` file-edge composites.
- [utils](./utils) &mdash; the helper catalog: slicing (`take` / `skip` / &hellip;), folding (`fold` / `scan` / `reduceStream`), stream adapters (`readableFrom`, &hellip;), line / UTF-8 / batch helpers, block file I/O, and the `pipe` / `drain` drivers.
- [streamPuller](./streamPuller) / [webStreamPuller](./webStreamPuller) &mdash; consume a Node `Readable` / Web `ReadableStream` as a non-destructive async iterator.

# Tuning and internals

For when it already works and you want more speed or more leverage:

- [highWaterMark](./highWaterMark) &mdash; tuning flow and backpressure.
- [Benchmarks](./benchmarks) &mdash; how performance is measured, and how to run them.
- [Typed streams](./typed-streams) &mdash; the TypeScript machinery behind pipeline I/O types.

# Reference

- [Release notes](./Release-notes) &mdash; the changelog.
