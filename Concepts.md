<!-- markdownlint-disable first-line-heading -->

This page explains the ideas behind `stream-chain` &mdash; the problem it solves, how it solves it, and the handful of concepts everything else builds on. If you would rather learn by reading code, [Intro by examples](./Intro) shows the same ideas as runnable pipelines.

# The problem

`stream-chain` processes streams of **objects** &mdash; records, not raw bytes &mdash; and is built for the big cases: multi-gigabyte database dumps, append-only logs, message queues, and other feeds that are generated continuously or are simply too large to hold in memory. You want to process them one record at a time: transform, filter, and enrich as they flow.

That sounds easy &mdash; chain a few functions and you are done. Real pipelines are harder, for four reasons:

- **Filtering** &mdash; a stage may want to drop a record (produce nothing).
- **Fan-out** &mdash; a stage may want to turn one record into several.
- **Asynchronous work** &mdash; stages talk to databases, networks, and files, so they have to `await`.
- **Backpressure** &mdash; stages run at different speeds. If a fast producer outruns a slow consumer, records pile up in memory until the process dies. Keeping memory flat means making the fast side _wait_ for the slow side &mdash; the essence of backpressure.

Node.js streams solve backpressure, but wiring a pipeline out of them by hand is verbose and easy to get wrong.

# Why streams?

Given the problem, why build on streams at all &mdash; rather than arrays or plain callbacks? Two reasons, both about scale:

- **I/O lives at the edges.** Your data sits in files, sockets, and pipes &mdash; byte and text streams that are read _sequentially_, which is exactly what the runtime and the OS are fastest at. Streams meet the data where it already is.
- **Backpressure.** When stages run at different speeds, streams let the slow side push back on the fast side, so records never pile up in memory. This is the one feature that makes constant-memory processing of an unbounded feed possible, and it is the main reason `stream-chain` is built on streams.

Everything else &mdash; the functions, the generators, the composition &mdash; exists to make streams _pleasant_ to use without giving up either of these.

# The idea

Write each stage as an ordinary function (or generator). `stream-chain` wires your functions &mdash; alongside any streams you already have &mdash; into a single pipeline that handles the streaming, the backpressure, and the lifecycle for you. The result is a standard [Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex) stream (or a Web Streams pair, or a bare async iterable &mdash; your choice of substrate), so it drops into pipelines you already have.

You think about _what each stage does to one record_. The library handles _how the records flow_.

```js
import chain from 'stream-chain';

const pipeline = chain([
  record => (record.active ? record : chain.none), // filter
  async record => ({...record, rate: await lookup(record.id)}), // async enrich
  record => chain.many([record, summarize(record)]) // fan-out
]);
```

# The model: one input, zero-to-many outputs

The one idea to internalize: **a stage maps each input to any number of outputs &mdash; zero, one, or many.** This is the _generator model_, and it is what makes pipelines expressive enough for real work.

A **generator stage** expresses it directly and lazily:

```js
function* (record) {
  if (!record.active) return; // zero outputs: drop it
  yield record; // one output...
  if (record.flagged) yield audit(record); // ...or more
}
```

A generator yields values one at a time and never accumulates, so memory stays flat no matter how much a stage fans out.

The generator is the _pure_ expression of the model. So why write a plain function at all? **Performance.** A plain function &mdash; even an `async` one &mdash; is faster than an async generator, which carries per-step overhead, so most stages are leaner written plain. `stream-chain` makes plain functions first-class and gives them a small vocabulary to express the same zero-to-many shape:

- Return a value &mdash; pass it on.
- Return **`chain.none`** &mdash; produce nothing (drop the record).
- Return **`chain.many([...])`** &mdash; produce several values at once.

`chain.none` and `chain.many` are the _transport_ that lets a plain function say what a generator says natively &mdash; so you get the generator model's expressiveness at a plain function's speed. `many()` collects its values in an array, so it holds them all in memory &mdash; fine for small, bounded fan-out, but for large or unbounded fan-out a generator stage is leaner. (`many([])` can express "no values", but `chain.none` is the cheaper, clearer way to say it &mdash; which is why it exists.)

Two more, for advanced control (they work only inside [gen()](./gen) / [fun()](./fun) segments, not raw streams):

- **`chain.finalValue(x)`** &mdash; emit `x` and skip the remaining stages of the block: the way to **short-circuit** a function pipeline when a stage hits an error or a sentinel (it is not passed to the rest of the chain).
- **`chain.stop`** &mdash; stop the pipeline early (useful for terminating otherwise-infinite sources).

Any stage may also be `async` (return a `Promise`) &mdash; the pipeline waits for it, holding backpressure while it does.

## A note on `null` / `undefined`

At the stream boundary &mdash; inside [chain()](<./chain()>), [asStream()](./asStream), and [asWebStream()](./asWebStream) &mdash; returning `null` or `undefined` _also_ drops the record, because Node streams reserve those values for end-of-stream signalling. But the lower-level compositors [gen()](./gen), [fun()](./fun), and [pipe()](./utils#utilspipejs), and the `stream-chain/core` `chain()` built on `gen()`, pass `null`/`undefined` through as ordinary values: a stage that returns nothing passes `undefined` on. So **`chain.none` is the one signal that means "drop" everywhere** &mdash; prefer it over returning `null` when you want the same behaviour in every context.

# Backpressure, handled

Backpressure is what keeps memory flat on a huge or never-ending stream. When a downstream stage is slow, `stream-chain` propagates the pressure back up the chain, so upstream stages &mdash; including async ones mid-`await` &mdash; pause until there is room. You never buffer the whole stream; only a small, bounded number of records are in flight at once.

This is why the library is built for huge streams specifically: the same pipeline that processes a 10 KB file processes a 10 TB one in constant memory. The native Web Streams adapter ([asWebStream()](./asWebStream)) extends this to **per-item** backpressure. The mechanics, the knobs, and the `highWaterMark` setting are covered in [highWaterMark](./highWaterMark).

# Building blocks: transducers and adapters

Beneath [chain()](<./chain()>) are two kinds of primitive.

**Transducers** compose a list of functions into one composed function, with no stream substrate involved:

- **[gen()](./gen)** &mdash; composes the functions into an **async generator**: feed it one input, iterate zero-to-many outputs, lazily. It is the memory-flat default, and it is what `chain()` groups your consecutive functions into for speed.
- **[fun()](./fun)** &mdash; composes them into a plain **function** that returns the whole batch of outputs for one input (collected in a `many()`). It predates async generators and is slightly faster on purely synchronous pipelines, but it holds every output per input in memory &mdash; so it is an **explicit import**, not a default. Reach for it only when per-input output is small and bounded.

**Adapters** lift a single function onto a stream substrate, when you need a standalone, reusable stream component:

- **[asStream()](./asStream)** &mdash; wraps a function as a Node `Duplex`.
- **[asWebStream()](./asWebStream)** &mdash; wraps a function as a Web Streams `{readable, writable}` pair, with per-item backpressure.

**[chain()](<./chain()>)** ties it together: it takes an array of functions, arrays, and streams and returns one `Duplex` you compose with `.pipe()` like any other stream. Crucially, it **groups runs of consecutive functions into a single `gen()`** instead of giving each its own stream: a `Duplex` per stage would pay Node's stream-machinery cost at every boundary, so merging the function-only runs keeps those boundaries off the hot path. ([How performance shaped this](#how-performance-shaped-this) collects the reasoning.)

# Three substrates: node, web, core

The same composition model runs on three substrates. The code you write is the same; pick by environment:

- **`stream-chain` / `stream-chain/node`** (default) &mdash; Node.js streams. The right choice for server-side work.
- **`stream-chain/web`** &mdash; native [Web Streams](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API), no Node-stream dependency. Browser-safe. (`/node` and `/web` are interchangeable at the `chain()` level &mdash; the same model and the same code inside the chain &mdash; but the streams they hand back have different APIs, so switching substrates is a real port of the surrounding code, not just an import change; see [Performance](./Performance#pick-the-leanest-substrate).)
- **`stream-chain/core`** &mdash; substrate-free async iterables: no `node:stream`, no Web Streams, just `for await...of`. The leanest base for embedding.

See the [subpath split](./Migration-V3-to-V4#3-subpath-split-node-web-core) for the details and migration notes.

# Getting objects in and out

`stream-chain` works in object mode: it moves records, not raw text or bytes. Turning bytes into objects, and objects back into bytes, happens at the **edges** of the pipeline. A source or sink can be anything that yields or accepts objects &mdash; a database cursor, an HTTP response, [stream-json](https://www.npmjs.com/package/stream-json) assembling tokens into objects, or your own generator.

For the most common on-disk case, **[JSONL](./jsonl)** ([JSON Lines](https://jsonlines.org/)) ships in the box: a parser and a stringer, plus fused file-edge composites `parseFile()` / `stringerToFile()` that read and write JSONL files as a single pipeline stage. JSONL is the batteries-included I/O for object streams &mdash; its [page](./jsonl) covers the full surface.

# TypeScript: a first-class binding

`stream-chain` is implemented in JavaScript, but its TypeScript bindings are not an afterthought &mdash; since 3.x they are part of the design, and one of the larger investments in the library. The type machinery is deliberately sophisticated: it deduces the input and output types of a pipeline from the stages you compose &mdash; including chains nested inside chains &mdash; so the type of `chain([...])` reflects what actually flows through it (see [typed streams](./typed-streams)).

This pays off twice. It helps you write _correct_ TypeScript &mdash; a stage whose input does not match the previous stage's output is caught at compile time, not at runtime. And it pays off in a modern editor even when you write plain JavaScript: the same types drive autocompletion, signature hints, and inline documentation, so typing and inspecting `stream-chain` code becomes a source of self-help rather than a trip to the docs.

# How performance shaped this

The model is simple; the _implementation_ is shaped almost entirely by one fact &mdash; `stream-chain` is built for huge data, where a tiny per-record cost multiplied by billions of records becomes hours or days. Small, compounding gains are worth real design effort, and three of the choices above come straight from that:

- **Plain functions are first-class, not only generators** &mdash; because a plain function (even `async`) outruns an async generator.
- **Consecutive functions are merged into one segment** &mdash; because a stream per stage would pay Node's stream-machinery cost at every boundary.
- **Two stream substrates, not one** &mdash; Web Streams are portable and convenient but currently slower than Node streams, so `stream-chain` keeps both rather than standardising on the slower one.

None of this changes what you _write_ &mdash; it stays "a function (or generator) per stage." It only changes what runs underneath. For the hands-on side &mdash; when streaming helps, how to keep stages on the fast path, and the numbers &mdash; see [Performance](./Performance) and [Benchmarks](./benchmarks).

# Where to go next

- **[Intro by examples](./Intro)** &mdash; these concepts as runnable pipelines.
- **[chain()](<./chain()>)** &mdash; the full factory API and every return-value rule.
- **[JSONL](./jsonl)** &mdash; reading and writing object streams from files.
- **[highWaterMark](./highWaterMark)** &mdash; tuning the flow and backpressure.
- **[Performance](./Performance)** &mdash; hints and best practices for going fast.
- **[Benchmarks](./benchmarks)** &mdash; how performance is measured.
