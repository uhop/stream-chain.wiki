*TBD: this is the 2.x version. It should be updated for the 3.x version.*

*(Since 2.2.0)*

`fold()` takes and combines values using a reduce function supplied by a user. When a stream is ended, `fold()` passes through a single value: the last value of an accumulator. The functionality is similar to [Array.prototype.reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce).

It is returned by `require('stream-chain/utils/fold')` and it is based on [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform).

Check out its sister utilities: [scan()](./utils:-scan()) and [Reduce](./utils:-Reduce). API-wise it is a twin of [scan()](./utils:-scan()).

# Factory function: `fold(options, initial)`

It takes one or two arguments and returns a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream.

`options` can be one of these:
  * an object detailed in the [Node's documentation](https://nodejs.org/api/stream.html#stream_new_stream_transform_options).
    * `readableObjectMode ` and `writableObjectMode` are always set to `true.
    * The following custom options are recognized:
      * *(optional)* `reducer` is a function or an asynchronous function, which takes a current accumulator value and a current item and returns a new accumulator value. Default: `(acc, value) => value`.
      * *(optional)* `initial` is an initial value of an accumulator. Default: `0`.
      * While both custom options above are marked as "optional" in reality they are rarely left to be defaults.
  * Otherwise, it is assumed to be a function, same as `reducer` described above.

The second argument `initial` is used only if `options` is a function. Otherwise, it is ignored. When used it is the `initial` described above.

## Static property: `fold.Constructor`

A constructor of the underlying stream class produced by `fold()`. Useful to inspect objects with `instanceof`.

## Static property: `fold.Constructor.make`

An alias to `fold`. Useful with metaprogramming.

# Examples

```js
const {chain} = require('stream-chain');
const fold = require('stream-chain/utils/fold');

const pipeline = chain([
  fold((acc, value) => acc + value, 0)
  // ... the rest of the pipeline
]);
// input:  1, 2, 3, 4, 5
// output: 15
```
