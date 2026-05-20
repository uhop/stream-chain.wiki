<!-- markdownlint-disable first-line-heading -->

`jsonl` is a module that parses and stringifies [JSON Lines](https://jsonlines.org/) files.

# `jsonl/parser.js`

This module defines the parser function: `parser([reviver])`. It takes an optional `reviver` function as
an argument and returns a function chain that parses [JSON Lines](https://jsonlines.org/) files.

As of _3.3.0_ `reviver` can be an object with two properties: `reviver` and `ignoreErrors`.
The first one is the function defined above and the second one is a boolean. If `ignoreErrors` is
truthy then all JSON parsing errors are ignored silently. It defaults to `false`.

The returned function is constructed with [gen()](./gen).

## Examples

```js
// const {chain} = require('stream-chain');
// const {parser} = require('stream-chain/jsonl/parser.js');

import chain from 'stream-chain';
import parser from 'stream-chain/jsonl/parser.js';

import fs from 'node:fs';
import zlib from 'node:zlib';

chain([
  fs.createReadStream(fileName),
  zlib.createGunzip(),
  parser(),
  x => console.log(x) // prints objects
]);
```

# `jsonl/parserStream.js`

This module defines the parser as a stream: `parserStream([options])`. It takes
an optional `options` object as an argument and returns a stream that parses
[JSON Lines](https://jsonlines.org/) files.

`options` is an object used by [asStream()](./asStream). It defaults `writableObjectMode`
to `false` and `readableObjectMode` to `true`. Additionally, it defines an optional `reviver`
function (see `parser()` above).

As of _3.3.0_ it defines an optional property `ignoreErrors`. If it is truthy then all JSON
parsing errors are ignored silently. It defaults to `false`.

Effectively, it is `parser()` wrapped with `asStream()` with the proper default for stream object modes.

<!-- markdownlint-disable-next-line no-duplicate-heading -->

## Examples

```js
// const {chain} = require('stream-chain');
// const {parserStream} = require('stream-chain/jsonl/parserStream.js');

import chain from 'stream-chain';
import parserStream from 'stream-chain/jsonl/parserStream.js';

import fs from 'node:fs';
import zlib from 'node:zlib';

chain([
  fs.createReadStream(fileName),
  zlib.createGunzip(),
  parserStream(),
  x => console.log(x) // prints objects
]);
```

# `jsonl/stringerStream.js`

This module defines the stringer as a stream: `stringerStream([options])`. It takes
an optional `options` object as an argument and returns a stream that stringifies
[JSON Lines](https://jsonlines.org/) files.

`options` is an object used by [Duplex](https://nodejs.org/api/stream.html#new-streamduplexoptions).
It defaults `writableObjectMode` to `true` and `readableObjectMode` to `false`. Additionally,
it defines the following optional properties to customize the output:

- `replacer` &mdash; a function. It is used as a second argument to [JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify).
- `space` &mdash; a number or a string. It is used as a third argument to [JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify).
- `prefix` &mdash; a string. It is used as a text to be prepended to the output. Defaults to an empty string.
- `suffix` &mdash; a string. It is used as a text to be appended to the output. Defaults to an empty string.
- `separator` &mdash; a string. It is used as a separator between items in the output. Defaults to a newline.
- `emptyValue` &mdash; a string. It is used as a text to be used when no values were present but the stream was closed. Defaults to `prefix + suffix`.

**Warning:** specifying `prefix`, `suffix`, `separator`, or `emptyValue` may result in an output
that is not valid JSON Lines.

<!-- markdownlint-disable-next-line no-duplicate-heading -->

## Examples

A simple JSONL output:

```js
// const {chain} = require('stream-chain');
// const {parser} = require('stream-chain/jsonl/parser.js');
// const {stringerStream} = require('stream-chain/jsonl/stringerStream.js');

import chain from 'stream-chain';
import parser from 'stream-chain/jsonl/parser.js';
import stringerStream from 'stream-chain/jsonl/stringerStream.js';

import fs from 'node:fs';
import zlib from 'node:zlib';

chain([
  fs.createReadStream(fileName),
  zlib.createGunzip(),
  parser(),
  x => [x], // wrap each object in an array
  stringerStream() // produces a valid JSON Lines file
]);
```

Return an array of objects:

```js
const asArray = stringerStream({
  prefix: '[',
  suffix: ']',
  separator: ','
});

// for a stream of numbers: 1, 2, 3
// it produces this string:
// [1,2,3]
```
