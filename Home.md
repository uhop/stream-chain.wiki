<!-- markdownlint-disable first-line-heading -->

**This is the home of the 4.x version.** Upgrading from 3.x? See the [Migration guide](./Migration-V3-to-V4). The home for 2.x is [here](V2-@-Home).

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/stream-chain.svg
[npm-url]: https://npmjs.org/package/stream-chain
[node-ci-img]: https://github.com/uhop/stream-chain/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/stream-chain/actions/workflows/tests.yml

`stream-chain` builds object-processing pipelines from plain functions, generators, and existing streams &mdash; handling [backpressure](https://nodejs.org/en/learn/modules/backpressuring-in-streams) for you &mdash; on Node streams, Web streams, or neither. This page routes you to the right doc; for the 30-second pitch, see the [README](https://github.com/uhop/stream-chain#readme).

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/stream-chain)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fstream-chain&type=wikis).

# Start here

New to `stream-chain`? Read in this order:

1. [Concepts](./Concepts) &mdash; the model (one input &rarr; zero-to-many outputs), why streams, and how performance shaped the design.
2. [Intro by examples](./Intro) &mdash; those concepts as runnable pipelines; the quickest way to see how it feels.
3. [chain()](<./chain()>) &mdash; the factory you'll actually call, and every return-value rule.
4. [Performance](./Performance) &mdash; once it works, how to keep it fast and how to package reusable components.

# Guides

- [Concepts](./Concepts) &mdash; the ideas behind the toolkit; grasp these and it becomes simple.
- [Intro by examples](./Intro) &mdash; common use cases as runnable code.
- [Performance](./Performance) &mdash; hints, best practices, and packaging components so they fuse.
- [Migration 3.x &rarr; 4.x](./Migration-V3-to-V4) &mdash; what changed and how to upgrade.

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

- [Performance](./Performance) &mdash; the fast-path playbook.
- [highWaterMark](./highWaterMark) &mdash; tuning flow and backpressure.
- [Benchmarks](./benchmarks) &mdash; how performance is measured, and how to run them.
- [Typed streams](./typed-streams) &mdash; the TypeScript machinery behind pipeline I/O types.
- [defs &sect; Stream type guards](./defs#stream-type-guards) &mdash; runtime Node-vs-Web stream predicates.

# Reference

- [Release notes](./Release-notes) &mdash; the changelog.
