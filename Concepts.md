<!-- markdownlint-disable first-line-heading -->

This page explains the ideas behind `stream-chain` &mdash; the problem it solves, how it solves it, and the handful of concepts everything else builds on. If you would rather learn by reading code, [Intro by examples](./Intro) shows the same ideas as runnable pipelines.

# The problem

`stream-chain` processes streams of **objects** &mdash; records, not raw bytes &mdash; and is built for the big cases: multi-gigabyte database dumps, append-only logs, message queues, and other feeds that are generated continuously or are simply too large to hold in memory. You want to process them one record at a time: transform, filter, and enrich as they flow.

That sounds easy &mdash; chain a few functions and you are done. Real pipelines are harder, for four reasons:

- **Filtering** &mdash; a stage may want to drop a record (produce nothing).
- **Fan-out** &mdash; a stage may want to turn one record into several.
- **Asynchronous work** &mdash; stages talk to databases, networks, and files, so they have to `await`.
- **Backpressure** &mdash; stages run at different speeds. If a fast producer outruns a slow consumer, records pile up in memory until the process dies. Keeping memory flat means making the fast side *wait* for the slow side &mdash; the essence of backpressure.

Node.js streams solve backpressure, but wiring a pipeline out of them by hand is verbose and easy to get wrong.

# The idea

Write each stage as an ordinary function (or generator). `stream-chain` wires your functions &mdash; alongside any streams you already have &mdash; into a single pipeline that handles the streaming, the backpressure, and the lifecycle for you. The result is a standard [Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex) stream (or a Web Streams pair, or a bare async iterable &mdash; your choice of substrate), so it drops into pipelines you already have.

You think about *what each stage does to one record*. The library handles *how the records flow*.

```js
import chain from 'stream-chain';

const pipeline = chain([
  record => (record.active ? record : chain.none), // filter
  async record => ({...record, rate: await lookup(record.id)}), // async enrich
  record => chain.many([record, summarize(record)]) // fan-out
]);
```

# The model: one input, zero-to-many outputs

The one idea to internalize: **a stage maps each input to any number of outputs &mdash; zero, one, or many.** This is the *generator model*, and it is what makes pipelines expressive enough for real work.

A **generator stage** expresses it directly and lazily:

```js
function* (record) {
  if (!record.active) return; // zero outputs: drop it
  yield record; // one output...
  if (record.flagged) yield audit(record); // ...or more
}
```

A generator yields values one at a time and never accumulates, so memory stays flat no matter how much a stage fans out.

A **plain function** can only `return` a single value, so `stream-chain` gives it a small vocabulary to express the rest:

- Return a value &mdash; pass it on.
- Return **`chain.none`** &mdash; produce nothing (drop the record).
- Return **`chain.many([...])`** &mdash; produce several values at once.

`chain.none` and `chain.many` are the *transport* that lets a plain function say what a generator says natively. `many()` collects its values in an array, so it holds them all in memory &mdash; fine for small, bounded fan-out, but for large or unbounded fan-out a generator stage is leaner. (`many([])` can express "no values", but `chain.none` is the cheaper, clearer way to say it &mdash; which is why it exists.)

Two more, for advanced control (they work only inside [gen()](./gen) / [fun()](./fun) segments, not raw streams):

- **`chain.finalValue(x)`** &mdash; use `x` as the chain's final value; it is not passed to the rest of the chain.
- **`chain.stop`** &mdash; stop the pipeline early (useful for terminating otherwise-infinite sources).

Any stage may also be `async` (return a `Promise`) &mdash; the pipeline waits for it, holding backpressure while it does.

## A note on `null` / `undefined`

At the stream boundary &mdash; inside [chain()](<./chain()>) and [asStream()](./asStream) &mdash; returning `null` or `undefined` *also* drops the record, because Node streams reserve those values for end-of-stream signalling. But the lower-level compositors [gen()](./gen) and [fun()](./fun) pass `null`/`undefined` through as ordinary values. So **`chain.none` is the one signal that means "drop" everywhere** &mdash; prefer it over returning `null` when you want the same behaviour in every context.

# Backpressure, handled

Backpressure is what keeps memory flat on a huge or never-ending stream. When a downstream stage is slow, `stream-chain` propagates the pressure back up the chain, so upstream stages &mdash; including async ones mid-`await` &mdash; pause until there is room. You never buffer the whole stream; only a small, bounded number of records are in flight at once.

This is why the library earns its keep on big data specifically: the same pipeline that processes a 10 KB file processes a 10 TB one in constant memory. The native Web Streams adapter ([asWebStream()](./asWebStream)) extends this to **per-item** backpressure. The mechanics, the knobs, and the `highWaterMark` setting are covered in [highWaterMark](./highWaterMark).

# Building blocks: transducers and adapters

Beneath [chain()](<./chain()>) are two kinds of primitive.

**Transducers** compose a list of functions into one composed function, with no stream substrate involved:

- **[gen()](./gen)** &mdash; composes the functions into an **async generator**: feed it one input, iterate zero-to-many outputs, lazily. It is the memory-flat default, and it is what `chain()` groups your consecutive functions into for speed.
- **[fun()](./fun)** &mdash; composes them into a plain **function** that returns the whole batch of outputs for one input (collected in a `many()`). It predates async generators and is slightly faster on purely synchronous pipelines, but it holds every output per input in memory &mdash; so it is an **explicit import**, not a default. Reach for it only when per-input output is small and bounded.

**Adapters** lift a single function onto a stream substrate, when you need a standalone, reusable stream component:

- **[asStream()](./asStream)** &mdash; wraps a function as a Node `Duplex`.
- **[asWebStream()](./asWebStream)** &mdash; wraps a function as a Web Streams `{readable, writable}` pair, with per-item backpressure.

**[chain()](<./chain()>)** ties it together: it takes an array of functions, arrays, and streams, groups the runs of functions into a `gen()` for efficiency, and returns one `Duplex` you compose with `.pipe()` like any other stream.

# Three substrates: node, web, core

The same composition model runs on three substrates. The code you write is the same; pick by environment:

- **`stream-chain` / `stream-chain/node`** (default) &mdash; Node.js streams. The right choice for server-side work.
- **`stream-chain/web`** &mdash; native [Web Streams](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API), no Node-stream dependency. Browser-safe. (`/node` and `/web` are interchangeable &mdash; swap if your performance landscape shifts.)
- **`stream-chain/core`** &mdash; substrate-free async iterables: no `node:stream`, no Web Streams, just `for await...of`. The leanest base for embedding.

See the [subpath split](./Migration-V3-to-V4#3-subpath-split-node-web-core) for the details and migration notes.

# Getting objects in and out

`stream-chain` works in object mode: it moves records, not raw text or bytes. Turning bytes into objects, and objects back into bytes, happens at the **edges** of the pipeline. A source or sink can be anything that yields or accepts objects &mdash; a database cursor, an HTTP response, [stream-json](https://www.npmjs.com/package/stream-json) assembling tokens into objects, or your own generator.

For the most common on-disk case, **[JSONL](./jsonl)** ([JSON Lines](https://jsonlines.org/)) ships in the box: a parser and a stringer, plus fused file-edge composites `parseFile()` / `stringerToFile()` that read and write JSONL files as a single pipeline stage. JSONL is the batteries-included I/O for object streams &mdash; its [page](./jsonl) covers the full surface.

# Where to go next

- **[Intro by examples](./Intro)** &mdash; these concepts as runnable pipelines.
- **[chain()](<./chain()>)** &mdash; the full factory API and every return-value rule.
- **[JSONL](./jsonl)** &mdash; reading and writing object streams from files.
- **[highWaterMark](./highWaterMark)** &mdash; tuning the flow and backpressure.
- **[Benchmarks](./benchmarks)** &mdash; how performance is measured.
