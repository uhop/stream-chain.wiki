<!-- markdownlint-disable first-line-heading -->

Just examples. Think about how you would do them without `stream-chain`.

- [Simple pipeline](#simple-pipeline)
- [Using asynchronous generators](#using-asynchronous-generators)
- [Combined functions](#combined-functions)
  - [Filter out values](#filter-out-values)
  - [Return a final value prematurely](#return-a-final-value-prematurely)
- [Create `Transform` out of functions](#create-transform-out-of-functions)
  - [Wrap a function](#wrap-a-function)
  - [Wrap and combine functions](#wrap-and-combine-functions)
- [Slicing streams](#slicing-streams)
  - [Take](#take)
  - [Skip](#skip)
  - [Take \& skip together](#take--skip-together)
  - [Conditional take](#conditional-take)
  - [Conditional skip](#conditional-skip)
  - [Conditional take \& skip together](#conditional-take--skip-together)
- [Folding AKA reducing](#folding-aka-reducing)
  - [Folding](#folding)
  - [Scanning](#scanning)
  - [Dedicated reducer](#dedicated-reducer)
- [Advanced use cases](#advanced-use-cases)
  - [Using many()](#using-many)
  - [Using asynchronous functions](#using-asynchronous-functions)

# Simple pipeline

```js
import chain from 'stream-chain';

import fs from 'node:fs';
import zlib from 'node:zlib';
import {Transform} from 'node:stream';

// the chain will work on a stream of number objects
const pipeline = chain([
  // transforms a value
  x => x * x,
  // returns several values
  x => [x - 1, x, x + 1],
  // waits for an asynchronous operation
  async x => await getTotalFromDatabaseByKey(x),
  // returns multiple values with a generator
  function* (x) {
    for (let i = x; i >= 0; --i) {
      yield i;
    }
  },
  // filters out even values
  x => (x % 2 ? x : chain.none),
  // uses an arbitrary transform stream
  new Transform({
    writableObjectMode: true,
    transform(x, _, callback) {
      // transform to text
      callback(null, x.toString());
    }
  }),
  // compress
  zlib.createGzip()
]);
// log errors
pipeline.on('error', error => console.log(error));
// use the pipeline, and save the result to a file
dataSource.pipe(pipeline).pipe(fs.createWriteStream('output.txt.gz'));
```

# Using asynchronous generators

```js
import chain from 'stream-chain';

const family = chain([
  async function* (person) {
    yield person;
    // asynchronously retrieve parents
    if (person.father) {
      yield await getPersonFromDB(person.father);
    }
    if (person.mother) {
      yield await getPersonFromDB(person.mother);
    }
    // asynchronously retrieve children, if any
    for (let i = 0; i < person.children; ++i) {
      yield await getPersonFromDB(person.children[i]);
    }
  },
  new Transform({
    writableObjectMode: true,
    transform(x, _, callback) {
      // transform to text
      callback(null, JSON.stringify(x));
    }
  }),
  zlib.createGzip(),
  fs.createWriteStream('families.json-stream.gz')
]);

people.pipe(family);
```

# Combined functions

A block of regular functions can be separated and included in an array. Functions in such block will be combined without using streams to improve the performance.

```js
import gen from 'stream-chain/gen.js';

const somePipe = [
  x => x * x,
  x => 2 * x
  // ... more stages
];

const otherPipe = gen(
  x => x + 1,
  x => Math.sqrt(x)
  // ... more stages
);

const myPipe = chain([
  somePipe,
  otherPipe
  // ... more stages
]);
```

## Filter out values

Returning `chain.none` terminates the pipeline. In the example below, it is used to filter out
all even values.

```js
import {chain, none, finalValue} from 'stream-chain';

const pipeline = chain([
  [x => (x % 2 ? x : none), x => x * x, x => 2 * x]
  // ... more stages
]);

// input: 1, 2, 3, 4
// output: 2, 18
```

## Return a final value prematurely

Wrapping value in `finalValue()` terminates a pipeline and uses the value as the final result.
The example below does not double odd values.

```js
const pipeline = chain([
  [x => x * x, x => (x % 2 ? finalValue(x) : x), x => 2 * x]
  // ... more stages
]);

// input: 1, 2, 3, 4
// output: 1, 8, 9, 32
```

# Create `Transform` out of functions

Sometimes all we need is to wrap a function into a [Transform](https://nodejs.org/api/stream.html#stream_duplex_and_transform_streams). It works with combined functions as well.

## Wrap a function

```js
import asStream from 'stream-chain/asStream.js';

const stream = asStream(x => x + 1);
```

## Wrap and combine functions

```js
const stream = asStream(
  gen(
    x => x * x,
    x => 2 * x
  )
);
```

# Slicing streams

## Take

This example processes only 5 items from the beginning of a stream.

```js
import take from 'stream-chain/utils/take.js';

const pipeline = chain([
  take(5)
  // ... more stages
]);
```

## Skip

This example skips 5 items from the beginning of a stream.

```js
import skip from 'stream-chain/utils/skip.js';

const pipeline = chain([
  skip(5)
  // ... more stages
]);
```

## Take & skip together

This example skips 5 items from the beginning of a stream and takes the next 5.

```js
import takeWithSkip from 'stream-chain/utils/takeWithSkip.js';

const lessEfficient = chain([
  skip(5),
  take(5)
  // ... more stages
]);

const moreEfficient = chain([
  takeWithSkip(5, 5)
  // ... more stages
]);
```

## Conditional take

Takes while a condition is true.

```js
import takeWhile from 'stream-chain/utils/takeWhile.js';

const pipeline = chain([
  takeWhile(item => item !== 'separator')
  // ... more stages
]);
```

## Conditional skip

Skips while a condition is true.

```js
import skipWhile from 'stream-chain/utils/skipWhile.js';

const pipeline = chain([
  skipWhile(item => item !== 'separator')
  // ... more stages
]);
```

## Conditional take & skip together

Processes data between first two separators.

```js
const pipeline = chain([
  skipWhile(item => item !== 'separator'),
  skip(1), // skip the separator
  takeWhile(item => item !== 'separator')
  // ... more stages
]);
```

# Folding AKA reducing

It is the same as [reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce) in JavaScript's arrays.

## Folding

```js
import fold from 'stream-chain/utils/fold.js';

const pipeline = chain([
  fold((acc, x) => acc + x, 0)
  // ... more stages
]);

// input: 1, 2, 3
// output: 6
```

## Scanning

`scan()` is like `fold()` but outputs all intermediate values of its accumulator.

```js
import scan from 'stream-chain/utils/scan.js';

const pipeline = chain([
  scan((acc, x) => acc + x, 0)
  // ... more stages
]);

// input: 1, 2, 3
// output: 1, 3, 6
```

## Dedicated reducer

`Reduce` is a [Writable](https://nodejs.org/api/stream.html#stream_writable_streams) stream, which is used at the end of a pipeline to accumulate items. Its accumulator is available as a property. It can be used like `fold()` and `scan()`.

```js
import reduceStream from 'stream-chain/utils/reduceStream.js';

const toArray = reduceStream((acc, x) => {
  acc.push(x);
  return acc;
}, []);

const pipeline = chain([
  // ... more stages
  toArray
]);

// input: 1, 2, 3
// toArray.accumulator is [1, 2, 3]
```

# Advanced use cases

## Using many()

```js
const pipeline = chain([
  x => many([x, 10 * x]),
  x => 2 * x
  // ... more stages
]);

// input: 1, 2, 3
// output: 2, 20, 4, 40, 6, 60
```

## Using asynchronous functions

```js
const pipeline = chain([
  async x => await getItemNumberFromDB(x),
  x => 2 * x
  // ... more stages
]);
```
