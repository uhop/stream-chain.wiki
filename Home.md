`stream-chain` creates a chain of streams out of regular functions, asynchronous functions, generators, and existing streams, while properly handling [backpressure](https://nodejs.org/en/docs/guides/backpressuring-in-streams/). The resulting chain is represented as a [Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex) stream, which can be combined with other streams in the usual way.

It is purpose is to simplify creating powerful object-processing pipelines. It eliminates a boilerplate helping to concentrate on functionality without losing the performance.

`stream-chain` is a lightweight, no-dependencies micro-package. It is distributed under New BSD license.

# Documentation

* Intro &mdash; see what it can do!
* Chain &mdash; the heart of the package.
* Various useful helpers:
  * Slicing utilities:
    * take &mdash; takes only a specified number of items from the stream. Can skip as well.
    * takeWhile &mdash; takes items while a condition is true.
    * skip &mdash; skips a specified number of items.
    * skipWhile &mdash; skips items while a condition is true.
  * Fold AKA reduce:
    * fold &mdash; accumulates items using a supplied reducer function until its stream is finished, then produces a result.
    * scan &mdash; updates an accumulator with each item and passes a current value of the accumulator. It is a companion to `fold`.
    * Reduce &mdash; a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream that accumulates items just like `fold`. The accumulator is available as a property on stream's instance.
  * Light-weight transducers:
    * comp &mdash; combines regular and asynchronous functions and generators into an efficient processing pipeline bypassing streams for efficiently. The result is packed as a [Transform](https://nodejs.org/api/stream.html#stream_duplex_and_transform_streams) stream or a function.