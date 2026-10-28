<!-- markdownlint-disable first-line-heading -->

`asStream()` creates a `Duplex` stream from any function. It supports regular functions,
asynchronous functions, generator functions, and asynchronous generator functions.
The result can be used as a regular stream.

In most cases you don't need to use it directly. It is used internally by
[chain()](<./chain()>).

The example of usage:

```js
import asStream from 'stream-chain/asStream.js';
// const {asStream} = require('stream-chain/asStream.js');
```

# `asStream(fn[, options])`

The function accepts the following arguments:

- `fn` &mdash; any function, generator function, or asynchronous function.
- `options` &mdash; an optional object used as an argument for the `Duplex` constructor.
  - See [Duplex](https://nodejs.org/api/stream.html#new-streamduplexoptions) for more details.
  - If not specified `readableObjectMode` and `writableObjectMode` are set to `true`.

The function returns a `Duplex` stream, which wraps the `fn`.

`fn` can use any special values defined in [defs](./defs) (and re-exported in [chain()](<./chain()>)):

- `none`, `null`, `undefined` &mdash; no value is produced. Node.js streams reserve `null`/`undefined` for end-of-stream signaling, so they are treated as `none`.
- `stop`, `Stop` &mdash; terminates the stream, after flushing the stages after the one that stopped (see [defs](./defs#stop)). Under `pipeline()` from `stream/promises`, see [chain()](<./chain()#returned-value-chainstop>) for the destinations that end cleanly.
- `many()` &mdash; multiple (or none) values are produced.
- `finalValue()` &mdash; its payload is treated as a regular value.
  - Native streams do not support this feature.

**Note:** This applies at every stage of a function list that `asStream()` wraps, such as a [gen()](./gen) pipeline. It differs from [gen()](./gen), [fun()](./fun), and [pipe()](./utils#utilspipejs) on their own, which are general-purpose compositors and pass `null`/`undefined` through the pipeline like any other value.

## Examples

```js
import asStream from 'stream-chain/asStream.js';

const stream = asStream(x => x * x);

dataSource.pipe(stream);
// if dataSource produces: 1, 2, 3
// then the result will be: 1, 4, 9
```

## See also

- [`asWebStream()`](./asWebStream) &mdash; the Web Streams counterpart. Same dual-role API (pass a Web Streams object &rarr; returned as-is; pass a function &rarr; returns a duplex pair).
- [highWaterMark](./highWaterMark) &mdash; backpressure tuning.
