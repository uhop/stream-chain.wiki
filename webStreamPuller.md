<!-- markdownlint-disable first-line-heading -->

`makeWebStreamPuller()` wraps a Web Streams `ReadableStream` as a non-destructive async iterator with an explicit `cancel(reason)` extension. It's a thin wrapper over the native `stream[Symbol.asyncIterator]({preventCancel: true})` &mdash; the wrapper adds `cancel(reason)` because the iterator-protocol `return()` can't carry a cancel reason cleanly (its argument is the iterator's completion value, not a cancel reason).

The example of usage:

```js
import makeWebStreamPuller from 'stream-chain/utils/webStreamPuller.js';
// const {makeWebStreamPuller} = require('stream-chain/utils/webStreamPuller.js');
```

# `makeWebStreamPuller(stream)`

The function accepts the following argument:

- `stream` &mdash; a Web Streams `ReadableStream`. A reader is acquired immediately, locking the stream.

The function returns a `WebStreamPuller<T>` &mdash; an async iterator with one extra method:

- `next()` &mdash; returns a `Promise<{value, done}>`. Resolves with `{value: chunk, done: false}` while items are flowing, `{value: undefined, done: true}` once the stream closes. Rejects with the stream's error reason if the stream errors.
- `return(value?)` &mdash; releases the reader lock without canceling the underlying stream. Returns `Promise<{value, done: true}>`. Automatically invoked by `for await` on `break`, `throw`, or early `return`. The source stream remains uncanceled.
- `cancel(reason?)` &mdash; releases the lock **and** cancels the underlying stream with `reason` (which the source's `cancel` algorithm receives). Returns `Promise<unknown>` (whatever the stream's cancel resolves to). Idempotent &mdash; a second call resolves to `undefined`.
- `[Symbol.asyncIterator]()` &mdash; returns `this`. Lets the puller be used in `for await (const v of puller)`.

## Why "non-destructive" matters

By default, breaking out of `for await (const v of webReadable)` calls `iter.return()` and triggers cancel on the underlying stream. For stream-merging / multi-pass use cases the consumer often wants to release the lock without telling the upstream "I'm done forever" &mdash; leaving the source available for another consumer downstream of the chain.

The native `stream[Symbol.asyncIterator]({preventCancel: true})` already provides this. `makeWebStreamPuller` is the no-typo-required form plus the `cancel(reason)` convenience.

## `cancel(reason)` vs `return()`

Two distinct intents:

- **`return()`** &mdash; "I'm done iterating; release the lock; **leave the source alive** for someone else." The protocol-standard cleanup hook. Fired automatically by `for await`.
- **`cancel(reason)`** &mdash; "I want the source to know consumers gave up; **tell it to cancel** with this reason." Not part of the iterator protocol &mdash; exposed as a separate method because `return(value)`'s argument is the completion value, not a cancel reason. Equivalent to calling `iter.return()` then `stream.cancel(reason)` manually.

## Examples

```js
import makeWebStreamPuller from 'stream-chain/utils/webStreamPuller.js';

// for-await -- break releases the lock but doesn't cancel
const puller = makeWebStreamPuller(readable);
for await (const chunk of puller) {
  if (shouldStop(chunk)) break;
  process(chunk);
}
console.log(readable.locked); // false (lock released by return())
// readable is still in its pre-iteration state -- caller can do more with it

// Explicit cancel with a reason
const puller2 = makeWebStreamPuller(readable);
await puller2.next();
await puller2.cancel(new Error('user aborted'));
// underlying source's `cancel` callback received the Error
```

## See also

- [`asWebStream()`](./asWebStream) &mdash; the inverse: wraps a function as a Web Streams duplex pair.
- [`makeStreamPuller()`](./streamPuller) &mdash; Node Streams counterpart.
- [`highWaterMark`](./highWaterMark) &mdash; backpressure background.
