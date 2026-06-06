<!-- markdownlint-disable first-line-heading -->

`gen()` creates a pipeline of functions that is wrapped as an asynchronous generator function.
All types of functions are supported in the pipeline.

In most cases you don't need to use it directly. It is used internally by the [chain()](<./chain()>) function.

The example of usage:

```js
import gen from 'stream-chain/gen.js';
// const {gen} = require('stream-chain/gen.js');
```

# `gen(...fns)`

The function takes a variable number of functions and returns an asynchronous generator function.

Functions run **left to right** &mdash; the value flows through them in array order, so `gen(f, g, h)` applies `f`, then `g`, then `h` (for a single plain value, `gen(f, g, h)(x)` produces `h(g(f(x)))`).

Instead of a function you can use an array &mdash; all arrays will be flattened and their elements
will be included verbatim. All falsy values will be simply ignored.

Functions can use any special values defined in [defs](./defs) (and re-exported in [chain()](<./chain()>)).

If at least one function is "flushable" (see [flushable functions](./defs#flushable-functions)) then
the generator function will be marked as flushable.

The resulting function will be marked as having a function list (see [function lists](./defs#function-lists)).

**Note on `null`/`undefined`:** `gen()` is a general-purpose compositor and passes `null`/`undefined` through the pipeline like any other value. This differs from [asStream()](./asStream) and [chain()](<./chain()>), which treat `null`/`undefined` as `none` (skip) because Node.js streams reserve these values for end-of-stream signaling. Use `none` explicitly for consistent skip behavior across all contexts.

## Examples

```js
import gen from 'stream-chain/gen.js';

const chain = gen(
  function* (n) {
    for (let i = 0; i < n; ++i) yield i;
  },
  x => x * x
);
for await (const i of chain(3)) {
  console.log(i); // 0, 1, 4
}
```
