<!-- markdownlint-disable first-line-heading -->

`gen()` creates a pipeline of functions that is wrapped as an asynchronous generator function.
All types of functions are supported in the pipeline.

In most cases you don't need to use it directly. It is used internally by the [chain()](./chain()) function.

The example of usage:

```js
// const {gen} = require('stream-chain');
// import {gen} from 'stream-chain';

// const gen = require('stream-chain/gen.js');
import gen from 'stream-chain/gen.js';
```

# `gen(...fns)`

The function takes a variable number of functions and returns an asynchronous generator function.

Instead of a function you can use an array &mdash; all arrays will be flattened and their elements
will be included verbatim. All falsy values will be simply ignored.

Functions can use any special values defined in [defs](./defs) (and re-exported in [chain()](./chain())).

If at least one function is "flushable" (see `flushable()` of [defs](./defs)) then
the generator function will be marked as flushable.

If a function is marked as having a function list (see `setFunctionList()` of [defs](./defs)) then
the list will be used instead of the function.

The resulting function will be marked as having a function list.

## Examples

```js
import gen from 'stream-chain/gen.js';

const chain = gen(
  function* (n) { for (let i = 0; i < n; i++) yield i; },
  x => x * x
);
for (const i of chain(3)) {
  console.log(i); // 0, 1, 4
}
```
