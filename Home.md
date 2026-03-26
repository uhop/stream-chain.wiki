<!-- markdownlint-disable first-line-heading -->

**This is the home of the 3.x version.** The home for 2.x can be found [here](./V2-@-Home).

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

# Documentation

- [Intro by examples](./Intro) &mdash; see what it can do!
- [chain()](<./chain()>) &mdash; the heart of the package (imported as `stream-chain`).
- Transducers:
  - [gen()](./gen) &mdash; creates an asynchronous generator from a list of functions.
  - [fun()](./fun) &mdash; creates an asynchronous function from a list of functions.
- Adapters:
  - [asStream()](./asStream) &mdash; converts a function into a transforming stream.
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
    - [reduceStream()](./utils#utilsreducestreamjs) &mdash; accumulates items using a supplied reducer function. The current value of the accumulator is available as a property on the stream's instance.
    - [scan()](./utils#utilsscanjs) &mdash; updates an accumulator with each item and passes the current value of the accumulator. It is a companion to [fold()](./utils#utilsfoldjs).
  - Stream adapters:
    - [readableFrom()](./utils#utilsreadablefromjs) &mdash; converts an iterable/iterator into
      a readable stream.
  - Stream helpers:
    - [fixUtf8Stream()](./utils#utilsfixutf8streamjs) &mdash; makes sure that chunks don't break
      multi-byte UTF-8 characters by repartitioning them.
    - [lines()](./utils#utilslinesjs) &mdash; emits lines from a stream of bytes line by line.
    - [batch()](./utils#utilsbatchjs) &mdash; groups items into batches.
  - [Typed streams](./typed-streams) &mdash; TypeScript helpers for working with typed streams.
- [Benchmarks](./benchmarks) &mdash; how to run benchmarks and what they measure.
