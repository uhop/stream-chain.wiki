<!-- markdownlint-disable first-line-heading -->

`fun()` is a function-form companion to [gen()](./gen). It wraps a list of functions
organized as a sequential pipeline, returning the **complete batch of outputs** for a
single input instead of yielding them one at a time.

# `fun(...fns)`

The differences with `gen()` are:

- It returns a function instead of an asynchronous generator function. For purely synchronous pipelines it returns a synchronous result; for asynchronous pipelines it returns a `Promise`.
- Values produced by generator functions are collected in arrays and passed with
  `many()` of [defs](./defs). See [many values](./defs#many-values).

## Why `fun()` exists alongside `gen()`

`fun()` is the **original** executor &mdash; it predates the async-generator syntax sugar
(`async function*`, `yield*`, etc.) that makes `gen()` ergonomic. Back then, returning
multiple values from a function meant returning a flat data structure; that's exactly
what `Many` was introduced for. `gen()` was added later, once the language let you
express the same semantics with a generator body.

`fun()` is kept around for two reasons:

1. **Historical / API stability** &mdash; it's part of the original surface and existing
   callers shouldn't have to migrate.
2. **Slightly faster than `gen()` on sync pipelines** &mdash; no async-generator frame per
   yield. If your pipeline is purely synchronous and per-input output is bounded,
   `fun()` can be the more efficient choice.

## Memory caveat

Because `fun()` returns the entire batch of outputs at once (collected into a `Many`),
its memory footprint scales with the **total number of values produced from a single
input**. If a stage in the pipeline emits unbounded values (a generator yielding many
items, an explicit `many([...])` of N items, etc.), `fun()` will hold all of them in
memory before returning.

`gen()`, by contrast, yields outputs one at a time and never accumulates &mdash; it is the
safer default for unbounded pipelines.

For this reason `fun()` requires an **explicit import** &mdash; it's available from
`stream-chain/fun.js` directly and via the `/web` and `/core` subpath chains, but it is
deliberately **not** re-exported from `stream-chain` / `stream-chain/node`. The friction
is intentional: it makes you think about the output-size profile before reaching for it.

Reach for `fun()` when:

- You know the output size per input is bounded and small (typical: 0-10 items).
- You want a synchronous result for synchronous pipelines (avoids the async-generator overhead &mdash; it's measurably faster).
- You need a callable function value, not a generator, for composing with other function-shaped APIs.

**Note on `null`/`undefined`:** Like `gen()`, `fun()` is a general-purpose compositor and passes `null`/`undefined` through the pipeline like any other value. This differs from [asStream()](./asStream) and [chain()](<./chain()>), which treat `null`/`undefined` as `none` (skip) because Node.js streams reserve these values for end-of-stream signaling. Use `none` explicitly for consistent skip behavior across all contexts.

**Note on `null`/`undefined`:** Like `gen()`, `fun()` is a general-purpose compositor and passes `null`/`undefined` through the pipeline like any other value. This differs from [asStream()](./asStream) and [chain()](<./chain()>), which treat `null`/`undefined` as `none` (skip) because Node.js streams reserve these values for end-of-stream signaling. Use `none` explicitly for consistent skip behavior across all contexts.

## Examples

```js
import fun from 'stream-chain/fun.js';
import {getManyValues} from 'stream-chain/defs.js';

const chain = fun(
  function* (n) {
    for (let i = 0; i < n; ++i) yield i;
  },
  x => x * x
);
for (const i of getManyValues(await chain(3))) {
  console.log(i); // 0, 1, 4
}
```
