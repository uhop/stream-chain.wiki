<!-- markdownlint-disable first-line-heading no-emphasis-as-heading -->

`chain()`, which is the default export of the `stream-chain` package, is a factory function that returns a stream based on [Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex). It chains its dependents in a single pipeline optionally binding `error` events. It accepts an array of streams or functions and combines them together efficiently. The result can be used as a regular stream.

Many details about this package can be discovered by looking at test files located in `tests/` and in the source code (`src/`).

# `chain(fns[, options])`

The function accepts the following arguments:

- `fns` is an array. Its items can be one of:
  - A function. Allowed: regular functions, asynchronous functions, generator functions, asynchronous generator functions.
  - [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream.
  - [Duplex](https://nodejs.org/api/stream.html#stream_class_stream_duplex) stream.
  - The very first stream can be [Readable](https://nodejs.org/api/stream.html#stream_class_stream_readable).
  - The very last stream can be [Writable](https://nodejs.org/api/stream.html#stream_class_stream_writable).
  - An array of functions, streams, or other arrays. Such arrays will be flattened and their elements are included verbatim.
  - All falsy values are simply ignored.
  - A web stream object. The `/node` chain (the default) adapts it to a corresponding Node stream:
    - `ReadableStream` &rArr; `Readable` (for the very first stream).
    - `WritableStream` &rArr; `Writable` (for the very last stream).
    - `{readable, writable}` pair &rArr; `Duplex`.
    - Adaptation uses `Readable.fromWeb()` / `Writable.fromWeb()` / `Duplex.fromWeb()` with `{objectMode: true}`. If you need different options, use the `fromWeb()` functions directly. _(For native, no-interop Web Streams chains, see [`stream-chain/web`](./Migration-V3-to-V4#3-subpath-split-node-web-core).)_
  - _Notes on how different values are handled can be found below._
- `options` is an optional object detailed in the [Node's documentation](https://nodejs.org/api/stream.html#stream_new_stream_duplex_options).
  - If `options` is not specified, or falsy, it is assumed to be an empty object.
  - If it doesn't specify `writableObjectMode` it is assumed to be `true`.
  - If it doesn't specify `readableObjectMode` it is assumed to be `true`.
  - Always make sure that `writableObjectMode` is the same as the corresponding object mode of the first stream, and `readableObjectMode` is the same as the corresponding object mode of the last stream.
    - Eventually both these modes can be deduced, but Node does not define the standard way to determine it, so currently it cannot be done reliably.
  - Additionally the following custom properties are recognized:
    - `noGrouping` is an optional boolean flag. If it is falsy (the default), all subsequent functions are going to be grouped together using `chain.gen()` function. The grouping of functions usually produces faster pipelines. Otherwise, every function will be wrapped as a separate stream.
    - `skipEvents` is an optional boolean flag. If it is falsy (the default), `'error'` events from all streams are forwarded to the created instance. If it is truthy, no event forwarding is made. A user can always do so externally or in a constructor of derived classes.

A resulting instance can be used to attach handlers for stream events.

```js
import chain from 'stream-chain';
// const {chain} = require('stream-chain');

const pipeline = chain([x => x * x, x => [x - 1, x, x + 1]]);
pipeline.on('error', error => console.error(error));
dataSource.pipe(pipeline);
```

Destroying the instance before both of its sides finish destroys all its internal streams. That happens when `stream.pipeline()` tears it down after a failure elsewhere, or when a `for await` loop over it ends early with `break`. A generator stage is stopped, and its `finally` runs. A clean end leaves the internal streams to finish on their own.

## Notes on how different `fns` values are handled

### Streams

Streams are used as is.

A web stream object passed to the `/node` chain (the default) is adapted to a Node stream with `{objectMode: true}`. To run a chain natively on Web Streams without Node-interop, import from [`stream-chain/web`](./Migration-V3-to-V4#3-subpath-split-node-web-core).

### Grouped functions

Functions can be grouped directly or indirectly (see `options.noGrouping` above) using [gen()](./gen). This function produces an asynchronous generator function, which can consume values and produce multiple (or no) results.

`chain()` can extract grouped functions and re-group them for efficiency. Users can create
custom pipelines and do not pay the price of the grouping.

### Functions

Functions are called in the order they are passed to `chain()` with two arguments: `chunk` and `encoding`
(see [Node's documentation](https://nodejs.org/api/stream.html#stream_transform_transform_chunk_encoding_callback)). The result of the function call is passed to the next function in the chain.

Values returned by a regular function can be interpreted differently. If a function throws an exception, it will be caught and passed to a callback generating a stream error.

#### Returned value: `null` or `undefined` or `chain.none`

It means "no value was produced", which effectively terminates the processing of the current value.
Nothing will be passed to the next function in the chain.

**Note:** This applies to `asStream()`, `asWebStream()`, and `chain()` from `stream-chain` and `stream-chain/web`, which treat `null`/`undefined` as `none` because Node.js streams reserve these values for end-of-stream signaling. `gen()`, `fun()`, `pipe()`, and `chain()` from `stream-chain/core`, however, are general-purpose compositors and pass `null`/`undefined` through the pipeline like any other value. Use `none` explicitly for consistent skip behavior across all contexts.

#### Returned value: `chain.stop`

This value means that nothing will be passed to the next function in the chain and the iterations
will be stopped. It is usually used to terminate potentially infinite loops.

**Important:** `chain.stop` works only within function chain segments created by [gen()](./gen) or
[fun()](./fun). The native streams do not support this feature treating it as `chain.none`.

After a stop, the chain's output ends at once, even if its input is still flowing: the chain reads the rest of its input and drops it, so a stop on an endless source still ends the output. Node's `pipeline()` from `stream/promises` reports this as an abort when its last step is an async generator function: the generator returns when the output ends, `pipeline()` destroys the chain while its input is still flowing, and the promise rejects with an `AbortError` after the values before the stop were delivered. This is Node's behavior: a plain `Transform` that ends its output early fails the same way. A `Writable` destination, the callback form of `pipeline()`, or a `for await` loop over the chain ends cleanly:

```js
import {createReadStream} from 'node:fs';
import {Writable} from 'node:stream';
import {pipeline} from 'node:stream/promises';
import chain from 'stream-chain';
import take from 'stream-chain/utils/take.js';

await pipeline(
  createReadStream('input.txt'),
  chain([take(10, chain.stop)]),
  new Writable({
    objectMode: true,
    write(chunk, _, callback) {
      console.log(chunk.length);
      callback();
    }
  })
);
```

#### Returned value: `Promise`

Asynchronous functions can return a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) or "thenable" (an object with a property `then()`). The processing will be delayed until the promise resolves or fails.

#### Returned value: generator

It can be a generator or an object with a property named `next()`. It will be iterated according to the [generator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Generator) protocol.

This case covers generator functions.

`next()` can return a `Promise` according to the [asynchronous generator](https://zaiste.net/nodejs_10_asynchronous_iteration_async_generators/) protocol.

This case covers asynchronous generator functions.

#### Returned value: `chain.many()`

`chain.many()` is a wrapper for an array holding multiple values (0 or more).
It cannot contain any special values. All values will be pushed to a stream sequentially.

#### Returned value: `chain.finalValue()`

`chain.finalValue()` is a wrapper for a single value. This value is not passed to
the next function in the chain. Instead it will be used as a final value of the chain.

**Important:** `chain.finalValue()` works only within function chain segments created by [gen()](./gen) or
[fun()](./fun). The native streams do not support this feature treating its payload as a regular value.

#### Returned value: anything else

Any other value is passed to the next function in the chain unchanged.

## TS-specific: `chainUnchecked<W, R>(fns[, options])`

_Since 3.4.0_

In the JS land it is an alias of `chain()`. In the TS land it is a version of `chain()`
that does not check the `fns` parameter type. If you want to specify input and output types,
you can do that explicitly with `W`and `R`.

Example:

```ts
import {chainUnchecked} from 'stream-chain';

const pipeline = chainUnchecked<number, number>([x => x * x]);
pipeline.on('error', error => console.error(error));
dataSource.pipe(pipeline);
```

# Properties

The following public properties are available: `streams`, `input`, `output`.

## `streams`

`streams` is an array of streams created by the constructor. Its values either [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) streams that use corresponding functions from a constructor parameter, or user-provided streams. All streams are already piped sequentially starting from the beginning.

This array is provided mainly to attach event handlers to individual components.

## `input`

`input` is the beginning of the pipeline. Effectively it is the first item of `streams`.

## `output`

`output` is the end of the pipeline. Effectively it is the last item of `streams`.

## Examples

Generally, a `Chain` instance should be used to represent a chain:

```js
const pipeline = chain([
  x => x * x,
  x => [x - 1, x, x + 1],
  new Transform({
    writableObjectMode: true,
    transform(chunk, _, callback) {
      callback(null, chunk.toString());
    }
  })
]);
dataSource.pipe(pipeline).pipe(zlib.createGzip()).pipe(fs.createWriteStream('output.txt.gz'));
```

But in some cases `input` and `output` provide better control over how a data processing pipeline should be organized:

```js
pipeline.output.pipe(zlib.createGzip()).pipe(fs.createWriteStream('output.txt.gz'));
dataSource.pipe(pipeline.input);
```

Please select what style you want to use, and never mix them together with the same object!

# Static properties

## Imports

For convenience of users, the module defines static properties on `chain` imported from other modules:

- `gen(...fns)` from [gen](./gen) module.
- `asStream(fn)` from [asStream](./asStream) module.
- Multiple imports from [defs](./defs) module:
  - Symbols: `none`, `stop`, `finalSymbol`, `manySymbol`, `flushSymbol`, `fListSymbol`.
  - Errors: `Stop`.
  - Makers of return values: `finalValue(value)`, `many(values)`.
  - Testers: `isFinalValue(value)`, `isMany(value)`, `isFlushable(value)`, `isFunctionList(value)`.
  - Getters: `getFinalValue(value)`, `getManyValues(value)`, `getFunctionList(value)`.
  - Setters: `flushable(value, final)`, `setFunctionList(value, fns)`, `clearFunctionList(fn)`.
  - Aliases: `final` (alias for `finalValue`).
  - _(Since 3.4.0)_ `Many`-related helpers: `toMany(value)`, `normalizeMany(value)`,
    `combineMany(...args)`, `combineManyMut(a, ...args)`.

See corresponding modules for details.

## `chain.dataSource(fn)`

This is a helper function. It takes a function or an iterable object and returns a function:

- If it is a function, it returns the function.
- If it is an asynchronously iterable object, it returns a function that returns an asynchronous iterator.
- If it is an iterable object, it returns a function that returns an iterator.

The returned iterator function is bound to its object.
