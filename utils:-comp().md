*(Since 2.2.0)*

`comp()` chains functions provided as arguments and wraps the result in a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream. Functions in a list are efficiently wired together without using streams making the whole construct more performant.

The current version of `comp()` is based on [asFun()](./utils:-asFun()).

# Examples

```js
const {chain, none} = require('stream-chain');
const comp = require('stream-chain/utils/comp');

const pipeline1 = chain([
  comp(
    x => x * x,
    x => x + 1,
    x => x % 2 ? none : x
  ),
  // ... the rest of the pipeline
]);
// input:  1, 2, 3, 4, 5
// output: 5, 17

// less performant version:
const pipeline2 = chain([
  x => x * x,
  x => x + 1,
  x => x % 2 ? none : x,
  // ... the rest of the pipeline
]);
// input:  1, 2, 3, 4, 5
// output: 5, 17
```
