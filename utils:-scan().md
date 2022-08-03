*TBD: this is the 2.x version. It should be updated for the 3.x version.*

*(Since 2.2.0)*

`scan()` takes and combines them using a reduce function supplied by a user passing through the latest (running) value of an accumulator unlike [fold()](./utils:-fold()), which passes it through only once when a stream ends.

It is returned by `require('stream-chain/utils/scan')` and it is based on [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform).

Check out its sister utilities: [fold()](./utils:-fold()) and [Reduce](./utils:-Reduce). API-wise it is a twin of [fold()](./utils:-fold()).

# Factory function: `scan(options, initial)`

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

## Static property: `scan.Constructor`

A constructor of the underlying stream class produced by `scan()`. Useful to inspect objects with `instanceof`.

## Static property: `scan.Constructor.make`

An alias to `scan`. Useful with metaprogramming.

# Examples

```js
const {chain} = require('stream-chain');
const scan = require('stream-chain/utils/scan');

const pipeline = chain([
  scan((acc, value) => acc + value, 0)
  // ... the rest of the pipeline
]);
// input:  1, 2, 3, 4, 5
// output: 1, 3, 6, 10, 15
```
