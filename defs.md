<!-- markdownlint-disable first-line-heading no-emphasis-as-heading -->

`defs` is a module, which defines all special constants and convenience methods
used in [chain()](<./chain()>).

Its properties are mixed in or otherwise duplicated and re-exported in other modules
like `chain()`.

Every special value and marker is a well-known symbol, `Symbol.for('object-stream.<name>')`.
A library can produce or recognize them by defining the same symbol, following the rules
on this page, without depending on stream-chain just to import it.

The example of usage:

```js
import {none} from 'stream-chain/defs.js';
// const {none} = require('stream-chain/defs.js');
```

# Special values in generators

A generator already expresses two of the markers natively, so **don't yield
them** &mdash; there is no point:

- `defs.none` &mdash; to skip an item, simply don't yield (`continue;` or a guard clause).
- `defs.many(...)` &mdash; to produce several values, `yield` each one (or `yield* anIterable`).

The same goes for the contents of a `defs.many(...)` array: plain values only
&mdash; no nested `many(...)`, and none of `none`, `stop`, or `finalValue(...)`.

The other two **are supported** from a generator, because a generator cannot
express them on its own:

- `defs.stop` &mdash; yield it to terminate the whole pipeline. A generator's own
  `return;` ends only that generator; `stop` ends everything (see [stop](#stop)).
- `defs.finalValue(x)` &mdash; yield it to emit `x` as the segment's final value,
  skipping the segment's remaining functions &mdash; something a plain generator
  cannot do (see [final values](#final-values)).

**Rule: once you issue `stop` or `finalValue(...)` from a generator, exit it.**
`return;` immediately and yield nothing else in that invocation &mdash; the
signal means "this generator is done," so producing more values after it is a
logic error.

# Special return values for functions

## `none`

`none` is a special value, which terminates the chain and produces no value.

```js
// import chain, {none} from 'stream-chain';
// import {chain, none} from 'stream-chain';
// const {chain, none} = require('stream-chain');

import chain from 'stream-chain';
import {none} from 'stream-chain/defs.js';

// a filter
dataSource.pipe(chain([x => x * x, x => (x % 2 == 0 ? none : x), x => 2 * x + 1]));
// skips even values

// if dataSource produces: 1, 2, 3
// then the result will be: 3, 19
```

This is the definition of `none`:

```js
const none = Symbol.for('object-stream.none');
```

**Note on `null`/`undefined`:** `asStream()`, `asWebStream()`, and `chain()` from `stream-chain` and `stream-chain/web` treat `null` and `undefined` as `none` at every stage, a `finalValue()` of them included, because Node.js streams reserve these values for end-of-stream signaling. `gen()`, `fun()`, `pipe()`, and `chain()` from `stream-chain/core`, however, are general-purpose compositors and pass `null`/`undefined` through the pipeline like any other value. Use `none` explicitly if you want consistent skip behavior across all contexts.

## `stop`

`stop` is a special value, which terminates the chain, produces no value, and stops further processing. Usually, it is used to terminate potentially infinite generators.

```js
// import chain, {stop} from 'stream-chain';
// const {chain, stop} = require('stream-chain');

import chain from 'stream-chain';
import {stop} from 'stream-chain/defs.js';

chain([
  function* () {
    for (let i = 0; ; ++i) yield i;
  },
  n => (n > 1000 ? stop : n)
]);
// a stream produces numbers from 0 to 1000 inclusively
```

This is the definition of `stop`:

```js
const stop = Symbol.for('object-stream.stop');
```

**How `stop` terminates.** `stop` is a sentinel; internally the executor
short-circuits by throwing a `Stop` exception, and how that surfaces depends on
how you consume the pipeline:

- **Stream pipelines** ([chain()](<./chain()>), [asStream()](./asStream),
  [asWebStream()](./asWebStream)) absorb the `Stop` and end the stream cleanly;
  release external resources through the stream lifecycle (`destroy` / `'close'`).
- **Functional pipelines** ([gen()](./gen), [fun()](./fun), and `stream-chain/core`
  consumed directly) let the `Stop` propagate to the consumer &mdash; wrap your
  `for await` in `try`/`catch` to release external resources and to tell an early
  stop from a natural end.

Either way a stopped generator stage is closed, so its `finally` runs. If that cleanup
throws, its error is what surfaces, in place of the `Stop`: the stop itself was a clean
end, and the cleanup failure is the only real error.

A stop is a clean end for the stages after the one that stopped: their
[flushable](#flushable-functions) stages are still flushed, so a sink after the stop
(a file writer, a batcher) writes or emits what it buffered. The stage that stopped
and the stages before it are not flushed. Stream pipelines do that flush themselves
before they end. With [gen()](./gen) and [fun()](./fun), the flush you call with `none`
covers only those stages, and [pipe()](./utils#utilspipejs) calls it for you before it
lets the `Stop` through ([drain()](./utils#utilsdrainjs) then ends the run normally). Like stream pipelines, `pipe()` flushes before it releases the
stage that stopped and the stages before it, so the output is written even when that
release fails. A stop during the flush itself works the same way: the stages
after the one that stopped are still flushed.

`stop` is interpreted only by stream-chain's own function executor (chain
functions, `gen()` / `fun()` blocks, generators, and functions wrapped by the
adapters). A foreign `Transform` does not run through it, so it does not interpret
`stop`.

# Final values

Helper functions to mark values as final. A final value stops the chain and returns its value.

**Scope.** `finalValue` is interpreted by stream-chain's function executor &mdash;
in chain functions, [gen()](./gen) / [fun()](./fun) blocks, generators, and
functions wrapped by [asStream()](./asStream) / [asWebStream()](./asWebStream). It
emits its payload and skips the remaining functions of the current segment. A
foreign `Transform` does not run through the executor, so it treats a `finalValue`
payload as ordinary data.

## `finalSymbol`

Used internally to mark a value as a final value. The definition:

```js
const finalSymbol = Symbol.for('object-stream.final');
```

## `finalValue(value)`

This is a helper factory function, which can be used in by chained functions.
It returns a special value, which terminates the chain and uses the passed value as the result of the chain.

```js
// import chain, {finalValue} from 'stream-chain';
// const {chain, finalValue} = require('stream-chain');

import chain from 'stream-chain';
import {finalValue} from 'stream-chain/defs.js';

dataSource.pipe(
  chain([
    [
      x => x * x,
      x => finalValue(x),
      x => 2 * x + 1 // will be skipped
    ]
  ])
);

// if dataSource produces: 1, 2, 3
// then the result will be: 1, 4, 9
```

## `isFinalValue(value)`

`isFinalValue(value)` is a companion to `finalValue()`. It checks if a value was marked as final returning a standard truthy/falsy result.

```js
// import chain, {finalValue, isFinalValue} from 'stream-chain';
// const {chain, finalValue, isFinalValue} = require('stream-chain');

import chain from 'stream-chain';
import {finalValue, isFinalValue} from 'stream-chain/defs.js';

dataSource.pipe(
  chain([
    x => {
      let result = finalValue(x);
      // ...
      if (isFinalValue(result)) {
        // do something
      } else {
        // do something else
      }
      // ...
    }
    // the rest of pipeline
  ])
);
```

## `getFinalValue(value)`

`getFinalValue(value)` is a companion to `finalValue()` and `isFinalValue()`. Its argument should be a wrapped final value. Its return will be an unwrapped value.

```js
// import chain, {finalValue, isFinalValue, getFinalValue} from 'stream-chain';
// const {chain, finalValue, isFinalValue, getFinalValue} = require('stream-chain');

import chain from 'stream-chain';
import {finalValue, isFinalValue, getFinalValue} from 'stream-chain/defs.js';

dataSource.pipe(
  chain([
    x => {
      let result = finalValue(42);
      // ...
      if (isFinalValue(result)) {
        const value = getFinalValue(result);
        console.log(value);
        // do something
      } else {
        console.log(result);
        // do something else
      }
      // ...
    }
    // the rest of pipeline
  ])
);
```

# Many values

The right way to return multiple values is to use a generator function. Sometimes it is not possible
to do that for some reason, e.g., because of performance considerations or for simplicity.

That's why there are helper functions that allow you to return multiple values from regular functions.

The obvious downside is that a generator function sends each value down the chain as soon as it is produced,
while a regular function will accumulate the values in an array before they are sent down the chain as
multiple values.

The other reason for this facility is historical: the `stream-chain` library was originally designed
when generators were not available. Now it can be used for backward compatibility.

## `manySymbol`

Used internally to mark a value as multiple values. The definition:

```js
const manySymbol = Symbol.for('object-stream.many');
```

## `many(values)`

This is a helper factory function, which is used to wrap arrays to be interpreted as multiple values returned from a function.

```js
// import chain, {many} from 'stream-chain';
// const {chain, many} = require('stream-chain');

import chain from 'stream-chain';
import {many} from 'stream-chain/defs.js';

dataSource.pipe(chain([x => many([x, x + 1, x + 2])]));

// if dataSource produces: 1, 5
// then the result will be: 1, 2, 3, 5, 6, 7
```

## `isMany(value)`

`isMany(value)` is a companion to `many()`. It checks if a value was marked as multiple values returning a standard truthy/falsy result.

```js
// import chain, {many, isMany} from 'stream-chain';
// const {chain, many, isMany} = require('stream-chain');

import chain from 'stream-chain';
import {many, isMany} from 'stream-chain/defs.js';

dataSource.pipe(
  chain([
    x => {
      let result = many([x, x + 1]);
      // ...
      if (isMany(result)) {
        // do something
      } else {
        // do something else
      }
      // ...
    }
    // the rest of pipeline
  ])
);
```

## `getManyValues(value)`

`getManyValues(value)` is a companion to `many()` and `isMany()`. Its argument should be a wrapped multiple value. Its return will be an unwrapped value (an array of values).

```js
// import chain, {many, isMany, getManyValues} from 'stream-chain';
// const {chain, many, isMany, getManyValues} = require('stream-chain');

import chain from 'stream-chain';
import {many, isMany, getManyValues} from 'stream-chain/defs.js';

dataSource.pipe(
  chain([
    x => {
      let result = many([1, 42, 99]);
      // ...
      if (isMany(result)) {
        const values = getManyValues(result);
        console.log(values);
        // do something
      } else {
        console.log(result);
        // do something else
      }
      // ...
    }
    // the rest of pipeline
  ])
);
```

## `toMany(value)`

_Since 3.4.0_

`toMany(value)` is a companion to `many()`. It converts a single value to a multiple value.

```js
// import {none, toMany} from 'stream-chain';
// const {none, toMany} = require('stream-chain');

import {none, toMany} from 'stream-chain/defs.js';

toMany(none); // => many([])
toMany(42); // => many([42])
toMany(many([1, 2, 3])); // => many([1, 2, 3])
```

`toMany()` returns a `Many` value.

## `normalizeMany(value)`

_Since 3.4.0_

`normalizeMany(value)` is a companion to `many()`. It converts a multiple value to a single value, if possible:

```js
// import {many, normalizeMany} from 'stream-chain';
// const {many, normalizeMany} = require('stream-chain');

import {many, normalizeMany} from 'stream-chain/defs.js';

normalizeMany(many([])); // => none
normalizeMany(many([1])); // => 1
normalizeMany(many([1, 2, 3])); // => many([1, 2, 3])
```

`normalizeMany()` returns `none`, if the value is an empty `Many` value. If it is a `Many` value
with a single value, it returns that value. Otherwise, it returns the original value.

## `combineMany(...args)`

_Since 3.4.0_

`combineMany(...args)` is a companion to `many()`. It takes any number of arguments and returns
a `Many` value containing all values from all arguments:

```js
// import {many, combineMany} from 'stream-chain';
// const {many, combineMany} = require('stream-chain');

import {many, combineMany} from 'stream-chain/defs.js';

combineMany(none, none); // => many([])
combineMany(none, 2); // => many([2])
combineMany(1, none); // => many([1])
combineMany(none, many([])); // => many([])
combineMany(1, many([])); // => many([1])
combineMany(none, many([1, 2, 3])); // => many([1, 2, 3])
combineMany(0, many([1, 2, 3])); // => many([0, 1, 2, 3])
combineMany(many([1]), many([2])); // => many([1, 2])
combineMany(1, 2, 3); // => many([1, 2, 3])
combineMany(many([1]), 2, many([3, 4])); // => many([1, 2, 3, 4])
```

`combineMany()` returns a new `Many` value. Arguments are unchanged. Values are concatenated
in the order they are provided.

## `combineManyMut(a, ...args)`

_Since 3.4.0_

`combineManyMut(a, ...args)` is a companion to `many()`. It takes a required first argument
and any number of additional arguments, returning a `Many` value containing all values.
This function is like `combineMany()`, but it can mutate `a` if it is a `Many` by appending
values from subsequent arguments. Only `a` may be modified; the rest are never mutated.

This function is provided for performance reasons and should be used with caution.

Example:

```js
// import {many, combineManyMut} from 'stream-chain';
// const {many, combineManyMut} = require('stream-chain');

import {many, combineManyMut} from 'stream-chain/defs.js';

let result = many([1, 2, 3]);
if (someFlag) {
  result = combineManyMut(result, many([4, 5, 6]));
}
// do something with result
```

# Flushable functions

Helper functions to mark a function as being flushable. A flushable function will be called
when the end of the stream is reached. When it happens, it will be called with a special value
`none` (see above). This value is never used in the normal course of processing. When it happens,
the function should produce delayed values, if any.

Unmarked functions are not flushable and will not be called when the end of the stream is reached.

## `flushSymbol`

Used internally to mark a function as being flushable. The definition:

```js
const flushSymbol = Symbol.for('object-stream.flush');
```

## `flushable(fn, final = null, abort = null)`

This function marks a function as being flushable. Its arguments are:

- `fn` is the function to be marked as flushable.
- `final` is an optional function that will be called when the end of the stream is reached with no arguments. Otherwise, `fn` will be called with a single argument `none` (see above). Defaults to `null`.
- `abort` is an optional function that releases the stage's resources (a file handle, a connection) when the pipeline ends abnormally: an error in another stage, an early `break`, a destroyed or cancelled stream, or a `stop` by this stage or a later one (the stages after the one that stopped are flushed instead). Defaults to `null`.

It returns the augmented/modified function.

[gen()](./gen), [asStream()](./asStream), and [asWebStream()](./asWebStream) call `abort` at most once, and never on a stage whose own `final` has completed. A stage whose `final` threw, or is still running when the pipeline is torn down, is aborted like the others, and an aborted stage is never flushed. `abort` can be called while a call to the stage is still in progress. It should release resources and not produce values: anything the stage buffered is dropped. If it throws or rejects, the error is reported like any failed cleanup, together with the pipeline's own error, if there is one. [fun()](./fun) has no teardown and never calls it. [asyncBlockWriter()](./utils#utilsasyncblockwriterjs) uses it to close its file.

```js
// import chain, {none, flushable} from 'stream-chain';
// const {chain, none, flushable} = require('stream-chain');

import chain from 'stream-chain';
import {none, flushable} from 'stream-chain/defs.js';

let acc = 0;

dataSource.pipe(
  chain([
    flushable(x => {
      if (x === none) {
        return acc; // return the accumulated value
      }
      acc += x;
      return none; // produce no result
    })
  ])
);
// if dataSource produces: 1, 2, 3
// then the result will be: 6
```

The same example can be reformulated like that:

```js
let acc = 0;

dataSource
  .pipe(chain([
    flushable(
      x => void acc += x,
      () => acc
    )
  ]));
// if dataSource produces: 1, 2, 3
// then the result will be: 6
```

## `abortSymbol`

Used internally to store a flushable's `abort` function. The definition:

```js
const abortSymbol = Symbol.for('object-stream.abort');
```

## `isFlushable(fn)`

`isFlushable(fn)` is a companion to `flushable()`. It checks if a function is marked as flushable.
It is mostly used internally.

# Function lists

Helper functions to mark a function as being a wrapper for a list of functions.
A function list is an array of functions used in chains.
It is a feature used internally to optimize pipelines:
when available a function list is inlined into the pipeline instead of using the wrapper function.
It is used by [gen](./gen) and [fun](./fun) modules.

This optimization is used for performance reasons and is enabled by default.

In some cases this it can cause logical problems. For example, if you use [finalValue()](#final-values)
it will not work as expected if you use a function list. Essentially it will be globalized.
If your intention was to confine the final value to a specific segment, use
[clearFunctionList()](#clearfunctionlistfn) to suppress the optimization.

## `fListSymbol`

Used internally to mark a function as being derived from a function list. The definition:

```js
const fListSymbol = Symbol.for('object-stream.fList');
```

## `setFunctionList(value, fns)`

This function marks a value as being derived from a function list. Its arguments are:

- `value` is the value to be marked, usually a function.
- `fns` is an array of functions.

It returns the augmented/modified value.

## `isFunctionList(fn)`

This function checks if a value is derived from a function list. It is mostly used internally.

## `getFunctionList(fn)`

This function extracts the function list from a value. It is mostly used internally.

## `clearFunctionList(fn)`

In some cases we want to suppress the function list optimization and use the wrapper function as is.
A good example would be final values scoped for a specific function list.
This function clears the function list from a value suppressing the optimization.

It returns `fn`.

Example:

```js
import {gen, clearFunctionList} from 'stream-chain';

// treated as a wrapper, the functions will be inlined
const p1 = gen(
  x => x + 1,
  x => x * x
);

// treated as an opaque function
const p2 = clearFunctionList(
  gen(
    x => x + 1,
    x => x * x
  )
);

const c1 = gen(p1, p2);
// effectively the same as:
const c2 = gen(
  x => x + 1,
  x => x * x,
  p2
);
```

# Stream type guards

Shape-based type predicates for distinguishing Node Streams from Web Streams. None of them import `node:stream` &mdash; all are pure duck-typing on method/state presence, so the Web guards are browser-safe to call. Used internally by `chain()` to dispatch incoming stream objects to the right adapter; exported for downstream consumers who need the same dispatch. Each is a stand-alone function: import it from `stream-chain/defs.js`, as shown below, or from any entry, such as `stream-chain`. They are likely to leave the public API in 5.0.

## Web Streams

```js
import {isReadableWebStream, isWritableWebStream, isDuplexWebStream} from 'stream-chain/defs.js';
```

- `isReadableWebStream(x)` &mdash; `true` if `x` looks like a Web Streams [`ReadableStream`](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream) (`getReader` + `pipeTo`).
- `isWritableWebStream(x)` &mdash; `true` if `x` looks like a Web Streams [`WritableStream`](https://developer.mozilla.org/en-US/docs/Web/API/WritableStream) (`getWriter` + `abort`).
- `isDuplexWebStream(x)` &mdash; `true` if `x` is a `{readable, writable}` pair (the shape returned by [`TransformStream`](https://developer.mozilla.org/en-US/docs/Web/API/TransformStream) and [`asWebStream`](./asWebStream)).

## Node Streams

```js
import {isReadableNodeStream, isWritableNodeStream, isDuplexNodeStream} from 'stream-chain/defs.js';
```

- `isReadableNodeStream(x)` &mdash; `true` if `x` looks like a Node [`Readable`](https://nodejs.org/api/stream.html#class-streamreadable) (or `Duplex`/`Transform`). Checks for `.pipe`/`.on`/`_readableState`.
- `isWritableNodeStream(x)` &mdash; `true` if `x` looks like a Node [`Writable`](https://nodejs.org/api/stream.html#class-streamwritable) (or `Duplex`/`Transform`). Checks for `.write`/`.on`/`_writableState`.
- `isDuplexNodeStream(x)` &mdash; `true` if `x` is a Node `Duplex`/`Transform`.

Node guards live in `defs.js` (not `node:stream`-importing code) so they can be called from any substrate without pulling Node Streams into a browser bundle.

# Exceptions

## `Stop`

Used to terminate the processing of a value by a pipeline. It can be thrown by any function in the pipeline.

Usually returning the `stop` value is more convenient than throwing it. Both have the
same effect: the stages after the one that stopped are flushed.

```js
// import chain, {Stop} from 'stream-chain';
// const {chain, Stop} = require('stream-chain');

import chain from 'stream-chain';
import {Stop} from 'stream-chain/defs.js';

chain([
  function* () {
    for (let i = 0; ; ++i) yield i;
  },
  n => {
    if (n > 1000) throw new Stop();
    return n;
  }
]);
// a stream produces numbers from 0 to 1000 inclusively
```

## `stopErrorSymbol`

Marks `Stop.prototype`. [isStop()](#isstoperror) checks it. The definition:

```js
const stopErrorSymbol = Symbol.for('object-stream.stopError');
```

A library that marks its own error class with this symbol throws a `Stop` that stream-chain recognizes, without depending on stream-chain:

```js
class Stop extends Error {}
Stop.prototype[Symbol.for('object-stream.stopError')] = 1;
```

## `isStop(error)`

`isStop(error)` is a companion to `Stop`. It checks if a value is a `Stop`, returning a standard truthy/falsy result. It checks the mark every `Stop` carries, not the class, so a `Stop` from a library that marks its own class (see [stopErrorSymbol](#stoperrorsymbol)) counts too, while `instanceof Stop` recognizes only stream-chain's class. stream-chain's own pipelines recognize a stop this way.

```js
// import {gen, stop, isStop} from 'stream-chain';
// const {gen, stop, isStop} = require('stream-chain');

import gen from 'stream-chain/gen.js';
import {stop, isStop} from 'stream-chain/defs.js';

const g = gen(x => (x > 2 ? stop : x));
try {
  for (const x of [1, 2, 3, 4]) {
    for await (const value of g(x)) console.log(value);
  }
} catch (error) {
  if (!isStop(error)) throw error;
  // the pipeline stopped at 3
}
```
