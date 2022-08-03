**This is the home of the previous version: 2.x.**

# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[![Known Vulnerabilities][snyk-img]][snyk-url]

[npm-img]:      https://img.shields.io/npm/v/stream-chain.svg
[npm-url]:      https://npmjs.org/package/stream-chain
[node-ci-img]:  https://github.com/uhop/stream-chain/workflows/Node.js%20CI/badge.svg?branch=master
[node-ci-url]:  https://github.com/uhop/stream-chain/actions?query=workflow%3A%22Node.js+CI%22
[snyk-img]:     https://snyk.io/test/github/uhop/stream-chain/badge.svg?targetFile=package.json
[snyk-url]:     https://snyk.io/test/github/uhop/stream-chain?targetFile=package.json

# About

`stream-chain` bridges JavaScript functions with streams efficiently. It creates a chain of streams out of regular functions, asynchronous functions, generators, and existing streams, while properly handling [backpressure](https://nodejs.org/en/docs/guides/backpressuring-in-streams/). The resulting chain is represented as a [Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex) stream, which can be combined with other streams in the usual way.

It is purpose is to simplify creating powerful object-processing pipelines. It eliminates a boilerplate helping to concentrate on functionality without losing the performance.

`stream-chain` is a lightweight, no-dependencies micro-package. It is distributed under New BSD license.

# Why?

Making processing pipelines appears to be easy: just chain functions one after another, and we are done. Real life pipelines filter objects out and/or produce more objects out of a few ones. On top of that, we have to deal with asynchronous operations, while processing or producing data: networking, databases, files, user responses, and so on. An unequal number of values per stage and unequal throughput of stages introduced problems like [backpressure](https://nodejs.org/en/docs/guides/backpressuring-in-streams/), which requires algorithms implemented by [streams](https://nodejs.org/api/stream.html).

While many API improvements were made to make streams easy to use, in reality, a lot of boilerplate is required when creating a pipeline. `stream-chain` eliminates many of them helping to keep your programs uncluttered and beautiful.

# Documentation

* [Intro by examples](./V2:-Intro) &mdash; see what it can do!
* [Chain](./V2:-Chain) &mdash; the heart of the package.
* Various useful helpers:
  * Slicing utilities:
    * [take()](./V2:-utils:-take()) &mdash; takes only a specified number of items from the stream. Can skip as well.
    * [takeWhile()](./V2:-utils:-takeWhile()) &mdash; takes items while a condition is true.
    * [skip()](./V2:-utils:-skip()) &mdash; skips a specified number of items.
    * [skipWhile()](./V2:-utils:-skipWhile()) &mdash; skips items while a condition is true.
  * Fold AKA reduce:
    * [fold()](./V2:-utils:-fold()) &mdash; accumulates items using a supplied reducer function until its stream is finished, then produces a result.
    * [scan()](./V2:-utils:-scan()) &mdash; updates an accumulator with each item and passes a current value of the accumulator. It is a companion to [fold()](./V2:-utils:-fold()).
    * [Reduce](./V2:-utils:-Reduce) &mdash; a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream that accumulates items just like [fold()](./V2:-utils:-fold()). The accumulator is available as a property on a stream's instance.
  * Light-weight transducers:
    * [comp()](./V2:-:-comp()) &mdash; combines regular and asynchronous functions and generators into an efficient processing pipeline bypassing streams for efficiently. The result is packed as a [Transform](https://nodejs.org/api/stream.html#stream_duplex_and_transform_streams) stream or a function.