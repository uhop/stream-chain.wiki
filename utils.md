<!-- markdownlint-disable first-line-heading -->

`utils` is a collection of useful utilities:

- Slicing:
  - [skip()](#utilsskipjs)
  - [skipWhile()](#utilsskipwhilejs)
  - [take()](#utilstakejs)
  - [takeWhile()](#utilstakewhilejs)
  - [takeWithSkip()](#utilstakewithskipjs)
- Folding AKA reducing:
  - [fold()](#utilsfoldjs)
  - [reduce()](#utilsreducejs)
  - [reduceStream()](#utilsreducestreamjs)
  - [scan()](#utilsscanjs)
- Adapting:
  - [makeStreamPuller()](#utilsstreampullerjs)
  - [makeWebStreamPuller()](#utilswebstreampullerjs)
  - [readableFrom()](#utilsreadablefromjs)
- Stream helpers:
  - [fixUtf8Stream()](#utilsfixutf8streamjs)
  - [lines()](#utilslinesjs)
  - [batch()](#utilsbatchjs)

# Slicing

## `utils/skip.js`

`skip(n)` skips `n` items from the beginning of a stream.

```js
// const {skip} = require('stream-chain/utils/skip.js');
import skip from 'stream-chain/utils/skip.js';

chain([
  dataStream,
  skip(5) // skip 5 items
]);
```

## `utils/skipWhile.js`

`skipWhile(fn)` skips items from the beginning of a stream until `fn` returns a falsy value.
`fn` is called with a single argument: the item. As soon as `fn` returns `false`,
all items will go through and the function will not be consulted anymore. `fn` can be
an asynchronous function.

```js
// const {skipWhile} = require('stream-chain/utils/skipWhile.js');
import skipWhile from 'stream-chain/utils/skipWhile.js';

chain([
  dataStream,
  skipWhile(item => item.foo === 'bar') // skip items until `foo` is not `bar`
]);
```

## `utils/take.js`

`take(n, finalValue)` takes `n` items from the beginning of a stream, then returns `finalValue`,
which defaults to `none` (see [defs](./defs) for more details). If you want to stop a stream early,
use `stop` as the `finalValue`.

```js
// const {take} = require('stream-chain/utils/take.js');
import take from 'stream-chain/utils/take.js';

chain([
  function* () {
    for (let i = 0; ; ++i) yield i;
  },
  take(5, stop) // take 5 items and stop the stream
]);
```

## `utils/takeWhile.js`

`takeWhile(fn, finalValue)` takes items from the beginning of a stream until `fn` returns a falsy value.
`fn` is called with a single argument: the item. As soon as `fn` returns `false`,
`takeWhile()` will start returning `finalValue`, which defaults to `none` (see [defs](./defs)
for more details) and `fn` will not be consulted anymore. `fn` can be an asynchronous function.
If you want to stop a stream early, use `stop` as the `finalValue`.

```js
// const {takeWhile} = require('stream-chain/utils/takeWhile.js');
import takeWhile from 'stream-chain/utils/takeWhile.js';

chain([
  function* () {
    for (let i = 0; ; ++i) yield i;
  },
  x => x * x,
  takeWhile(item => item < 55, stop) // take items less than 55 and stop the stream
]);
```

## `utils/takeWithSkip.js`

`takeWithSkip(n, skip, finalValue)` skips `skip` items from the beginning of a stream, then takes
`n` items. See notes on `finalValue` in the `take()` section above. `skip` defaults to `0`.

```js
// const {takeWithSkip} = require('stream-chain/utils/takeWithSkip.js');
import takeWithSkip from 'stream-chain/utils/takeWithSkip.js';

chain([
  function* () {
    for (let i = 0; ; ++i) yield i;
  },
  takeWithSkip(5, 2, stop) // skip 2 items, take 5 items
]);
```

# Folding AKA reducing

## `utils/fold.js`

`fold(fn, initialValue)` reduces a stream into a single value. `fn` is called with two arguments:
the accumulator and the current item. The accumulator is the result of the previous call to `fn` or
`initialValue` for the very first call. `fn` can be an asynchronous function.

```js
// const {fold} = require('stream-chain/utils/fold.js');
import fold from 'stream-chain/utils/fold.js';

chain([
  function* () {
    for (let i = 0; i < 4; ++i) yield i;
  },
  fold((acc, item) => acc + item, 0)
]);
// produces: 6
```

## `utils/reduce.js`

`reduce()` is an alias for `fold()`.

## `utils/reduceStream.js`

`reduceStream()` is a stream version of `reduce()`. Unlike `reduce()`, it returns
a [Writable](https://nodejs.org/api/stream.html#class-streamwritable) stream.
The function supports two signatures:

- `reduceStream(fn, initialValue)` &mdash; this signature corresponds to `reduce()` above.
- `reduceStream(options)` &mdash; `options` is an object used to initialize [Writable](https://nodejs.org/api/stream.html#new-streamwritableoptions) with the following custom options:
  - `objectMode` is set to `true` by default.
  - `initial` is an initial value of an accumulator. Default: `0`.
  - `reducer` is a function or an asynchronous function, which takes a current accumulator value and a current item and returns a new accumulator value. Default: `(acc, value) => value`.

`reducer` is called in the context of the created stream. It takes two arguments:
the current accumulator value and the current item.

The returned stream is a writable stream. It has a special property `accumulator` which contains
the current accumulator value.

```js
// const {reduceStream} = require('stream-chain/utils/reduceStream.js');
import reduceStream from 'stream-chain/utils/reduceStream.js';

const r = reduceStream((acc, x) => acc + x, 0);

chain([
  function* () {
    for (let i = 0; i < 4; ++i) yield i;
  },
  r
]);

// when we are done
console.log(r.accumulator); // 6
```

## `utils/scan.js`

`scan(fn, initialValue)` is a companion to `fold()`, but unlike `fold()`, on every incoming item
it returns the current accumulator value. `fn` is called with two arguments: the accumulator and
the current item. `fn` can be an asynchronous function.

```js
// const {scan} = require('stream-chain/utils/scan.js');
import scan from 'stream-chain/utils/scan.js';

chain([
  function* () {
    for (let i = 0; i < 4; ++i) yield i;
  },
  scan((acc, item) => acc + item, 0) // produces: 0, 1, 3, 6
]);
```

# Adapting

## `utils/streamPuller.js`

`makeStreamPuller(stream)` wraps a Node `Readable` as a non-destructive async iterator. Built on Node's built-in `stream.iterator({destroyOnReturn: false})` &mdash; preserves the original `'error'` value (no `AbortError` wrapping), synthesizes `Error('Premature close')` if the source is destroyed without `'end'`, and breaks out of `for await` without destroying the source.

Returns an `AsyncIterableIterator<T>` exposing `next()`, `return()`, and `[Symbol.asyncIterator]()`. See the dedicated [makeStreamPuller()](./streamPuller) page.

```js
import makeStreamPuller from 'stream-chain/utils/streamPuller.js';

for await (const v of makeStreamPuller(readable)) {
  if (shouldStop(v)) break; // source remains usable
}
```

## `utils/webStreamPuller.js`

`makeWebStreamPuller(stream)` wraps a Web Streams `ReadableStream` as a non-destructive async iterator. Built on the native `stream[Symbol.asyncIterator]({preventCancel: true})` plus a `cancel(reason)` extension &mdash; the iterator-protocol `return()` can't carry a cancel reason, so cancel-with-reason is a separate method.

Returns a `WebStreamPuller<T>` exposing `next()`, `return()`, `cancel(reason?)`, and `[Symbol.asyncIterator]()`. See the dedicated [makeWebStreamPuller()](./webStreamPuller) page.

```js
import makeWebStreamPuller from 'stream-chain/utils/webStreamPuller.js';

const puller = makeWebStreamPuller(readable);
for await (const v of puller) {
  /* ... */
}
await puller.cancel(new Error('user aborted'));
```

## `utils/readableFrom.js`

`readableFrom(options)` adapts an iterable/iterator to a [Readable](https://nodejs.org/api/stream.html#class-streamreadable) stream.

`options` is an object used to initialize [Readable](https://nodejs.org/api/stream.html#new-streamreadableoptions) with the following custom options:

- `objectMode` is set to `true` by default.
- `iterable` is an iterable/iterator, which will be a source of items.

```js
// const {readableFrom} = require('stream-chain/utils/readableFrom.js');
import readableFrom from 'stream-chain/utils/readableFrom.js';

chain([
  readableFrom({iterable: [1, 2, 3]}),
  x => console.log(x) // 1, 2, 3
]);
```

# Stream helpers

## `utils/fixUtf8Stream.js`

`fixUtf8Stream()` is a function that emits valid UTF-8 strings from a stream of bytes
by repartitioning chunks.

It solves a simple problem: streams are not aware of any encodings and can read bytes
breaking multi-byte characters. It is fine when we are dealing with ASCII, but will break
international characters and symbols.

Usually it goes in the pipeline before any other text processing. Note that included
JSONL parsers already use it so it is not necessary to include it. See the [jsonl](./jsonl)
module for more details.

```js
// const fixUtf8Stream = require('stream-chain/utils/fixUtf8Stream.js');
import fixUtf8Stream from 'stream-chain/utils/fixUtf8Stream.js';

chain([
  fixUtf8Stream()
  // ...
]);
```

The decoder picks itself: `TextDecoder` by default — works in every runtime
(Node, Bun, Deno, browser). On Node, it asynchronously upgrades to
`node:string_decoder` (≈2–4× faster on byte chunks) without blocking module
load. The upgrade is fire-and-forget: composing `fixUtf8Stream()` before it
lands yields a `TextDecoder`-backed stage (still correct); composing after
yields the faster one.

For workloads where the Node fast path matters from the first call, the named
export `whenReady()` returns a `Promise` that resolves once the upgrade has
landed (or immediately on non-Node):

```js
import fixUtf8Stream, {whenReady} from 'stream-chain/utils/fixUtf8Stream.js';

await whenReady(); // optional — only needed for the Node fast path on first call
chain([fixUtf8Stream() /* ... */]);
```

## `utils/lines.js`

`lines()` is a function that emits lines from a stream of bytes line by line.

```js
// const {lines} = require('stream-chain/utils/lines.js');
import lines from 'stream-chain/utils/lines.js';

chain([
  lines()
  // ...
]);
```

## `utils/batch.js`

`batch(size)` is a function that emits batches of `size` items as arrays. The last batch may be
smaller than `size`.

```js
// const {batch} = require('stream-chain/utils/batch.js');
import batch from 'stream-chain/utils/batch.js';

chain([
  function* () {
    for (let i = 0; i < 10; ++i) yield i;
  },
  batch(3) // produces: [0, 1, 2], [3, 4, 5], [6, 7, 8], [9]
]);
```
