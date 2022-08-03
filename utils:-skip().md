*TBD: this is the 2.x version. It should be updated for the 3.x version.*

*(Since 2.2.0)*

`skip()` skips a given number of items from a stream. It is returned by `require('stream-chain/utils/skip')` and it is based on [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform).

# Factory function: `skip(options)`

It takes `options` and returns a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream.

`options` can be one of these:
  * an object detailed in the [Node's documentation](https://nodejs.org/api/stream.html#stream_new_stream_transform_options).
    * `readableObjectMode ` and `writableObjectMode` are always set to `true.
    * The following custom options are recognized:
      * *(optional)* `n` is a non-negative integer indicating how many items to skip. Default: `0`.
  * Otherwise it is assumed to be a non-negative integer, same as `n` described above.

## Static property: `skip.Constructor`

A constructor of the underlying stream class produced by `skip()`. Useful to inspect objects with `instanceof`.

## Static property: `skip.Constructor.make`

An alias to `skip`. Useful with metaprogramming.

# Examples

```js
const {chain} = require('stream-chain');
const skip = require('stream-chain/utils/skip');

// skip 10 items
const pipeline = chain([
  skip(10)
  // ... the rest of the pipeline
]);
```
