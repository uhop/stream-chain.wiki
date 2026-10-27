<!-- markdownlint-disable first-line-heading -->

`jsonl` is a module that parses and stringifies [JSON Lines](https://jsonlines.org/) files.

Substrate parity: parser and stringer are available for both Node Streams and Web Streams.

| Node                                     | Web                                            |
| ---------------------------------------- | ---------------------------------------------- |
| [parserStream](#jsonlparserstreamjs)     | [parserWebStream](#jsonlparserwebstreamjs)     |
| [stringerStream](#jsonlstringerstreamjs) | [stringerWebStream](#jsonlstringerwebstreamjs) |

The substrate-free `parser()` function works on both sides &mdash; lift it via `asStream`/`asWebStream` (or just drop it into a `chain([...])` &mdash; the chain factory does the lifting for you).

For reading from / writing to local files, the [file-edge composites](#file-edge-composites) (`parseFile` / `stringerToFile`) replace the `fs.createReadStream(...) -> parserStream() -> ...` and `... -> stringerStream() -> fs.createWriteStream(...)` patterns with a single fused pipeline that skips the per-chunk Transform/Writable boundaries &mdash; substantially faster for round-trip workloads.

Sections on this page:

- Parsers:
  - [`jsonl/parser.js`](#jsonlparserjs) &mdash; substrate-free function pipeline; also exports `jsonlParser` (raw per-line factory).
  - [`jsonl/parserStream.js`](#jsonlparserstreamjs) &mdash; Node `Duplex`.
  - [`jsonl/parserWebStream.js`](#jsonlparserwebstreamjs) &mdash; Web Streams duplex pair.
- Stringers:
  - [`jsonl/stringer.js`](#jsonlstringerjs) &mdash; function-pipeline flushable (canonical building block).
  - [`jsonl/stringerStream.js`](#jsonlstringerstreamjs) &mdash; Node `Transform`.
  - [`jsonl/stringerWebStream.js`](#jsonlstringerwebstreamjs) &mdash; Web Streams `TransformStream`.
- [Factory-bundled entries](#factory-bundled-entries) &mdash; one factory carrying `.asStream` / `.asWebStream`, plus `node/jsonl` & `web/jsonl` barrels.
- [File-edge composites](#file-edge-composites) (Node-only):
  - [`jsonl/file/parser.js`](#jsonlfileparserjs) &mdash; `parseFile()`.
  - [`jsonl/file/stringer.js`](#jsonlfilestringerjs) &mdash; `stringerToFile()`.
  - [Supporting helpers](#supporting-helpers).

# `jsonl/parser.js`

This module defines the parser function: `parser([options])`. It takes an optional `options` object (or a reviver function directly, as a shorthand) and returns a function chain that parses [JSON Lines](https://jsonlines.org/) files. Emitted records are `{key, value}` where `key` is the zero-based input line index and `value` is the parsed object.

Empty lines are dropped silently.

`options` recognizes:

- `reviver` &mdash; optional `JSON.parse` reviver function.
- `ignoreErrors` (boolean) &mdash; if truthy, lines that fail to parse are dropped silently. The line counter still increments on every line including the failed ones, so the keys reflect the source line index with gaps (e.g. `{key:0}, {key:2}, {key:4}` for "good, bad, good, bad, good"). Backwards-compatible behavior.
- `errorIndicator` (any value, presence-checked) &mdash; alternative error handling. When the option is set (even to `undefined`), parse failures don't propagate as exceptions; instead the indicator value &mdash; or its return value, if it's a function &mdash; replaces the failed line. The line counter only increments on emit, so the keys stay sequential.
  - `errorIndicator: undefined` &mdash; drop the failed line (counter doesn't bump).
  - `errorIndicator: null` &mdash; emit `{key: N, value: null}` for the failed line (counter bumps).
  - `errorIndicator: (error, input, reviver) => unknown` &mdash; the return value replaces the line. Returning `undefined` drops it.
- When both `errorIndicator` and `ignoreErrors` are set, `errorIndicator` wins.
- `ignoreBOM` (boolean, default: `false`) &mdash; keep a byte-order mark (U+FEFF) at the start of the input. By default it is dropped, as [fixUtf8Stream()](./utils#utilsfixutf8streamjs) describes, whether the input arrives as bytes or strings.

The returned function is constructed with [gen()](./gen).

A raw export complements the streaming form:

- `jsonlParser(options?)` &mdash; the per-line factory without the `fixUtf8Stream -> lines` input front. Use when chunks already arrive line-aligned and the standard front is unnecessary.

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

With `errorIndicator` to keep going through malformed lines while preserving sequential keys:

```js
import parser from 'stream-chain/jsonl/parser.js';

chain([
  fs.createReadStream('mixed.jsonl'),
  parser({errorIndicator: (err, line) => ({_error: err.message, _line: line})}),
  rec => console.log(rec) // {key, value}; value is either parsed JSON or the error envelope
]);
```

# `jsonl/parserStream.js`

This module defines the parser as a stream: `parserStream([options])`. It takes
an optional `options` object as an argument and returns a stream that parses
[JSON Lines](https://jsonlines.org/) files.

`options` is an object used by [asStream()](./asStream). It defaults `writableObjectMode`
to `false` and `readableObjectMode` to `true`. Additionally it forwards the parser-specific
options (`reviver`, `ignoreErrors`, `errorIndicator`, `ignoreBOM`) &mdash; see [`jsonl/parser.js`](#jsonlparserjs)
for their semantics.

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

# `jsonl/parserWebStream.js`

This module defines the parser as a Web Streams duplex pair: `parserWebStream([options])`. It is `parser()` wrapped with [asWebStream()](./asWebStream), symmetric to `parserStream` for the Web Streams substrate.

`options` is the standard `asWebStream` options shape plus the parser-specific knobs:

- `reviver` &mdash; optional `JSON.parse` reviver function.
- `ignoreErrors` (boolean) &mdash; if truthy, lines that fail to parse are dropped silently (counter still bumps).
- `errorIndicator` &mdash; value or function used to substitute for failed lines instead of throwing; see [`jsonl/parser.js`](#jsonlparserjs) for the precise semantics.
- `ignoreBOM` (boolean) &mdash; keep a byte-order mark at the start of the input; see [`jsonl/parser.js`](#jsonlparserjs).
- `strategy` / `readableStrategy` / `writableStrategy` &mdash; Web Streams `QueuingStrategy` options.

Returns `{readable, writable}` where each emitted record is `{key, value}`: `key` is the zero-based line index in the input, `value` is the parsed object.

<!-- markdownlint-disable-next-line no-duplicate-heading -->

## Examples

```js
// const {parserWebStream} = require('stream-chain/jsonl/parserWebStream.js');

import chain from 'stream-chain/web';
import parserWebStream from 'stream-chain/jsonl/parserWebStream.js';

const c = chain([
  parserWebStream(),
  obj => console.log(obj) // {key: N, value: parsedObject}
]);
fetchedReadableStream.pipeTo(c.writable);
```

# `jsonl/stringer.js`

Function-pipeline JSONL stringer: `stringer([options])`. Returns a [flushable](./defs#flushable-functions) suitable as a stage in a `gen([...])` or `chain([...])` pipeline &mdash; one input value becomes one JSON-stringified line, separated by `separator` (default `"\n"`), with optional `prefix` / `suffix` / `emptyValue` framing.

This is the canonical stringer building block. `stringerStream` (Node `Transform`) and `stringerWebStream` (Web `TransformStream`) keep their existing stream-shaped contracts for stream consumers; the function form is what the [file-edge `stringerToFile`](#jsonlfilestringerjs) composes with.

`options` recognizes the same fields as [stringerStream](#jsonlstringerstreamjs): `prefix`, `suffix`, `separator`, `emptyValue`, `replacer`, `space`.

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

# `jsonl/stringerWebStream.js`

This module defines the stringer as a Web Streams [TransformStream](https://developer.mozilla.org/en-US/docs/Web/API/TransformStream): `stringerWebStream([options])`. Symmetric to `stringerStream` for the Web Streams substrate &mdash; same JSON serialization, same `prefix`/`suffix`/`separator`/`emptyValue` contract, same `replacer`/`space` arguments to `JSON.stringify()`. The transform stage is synchronous, so a `TransformStream` is the natural shape; `flush()` emits the suffix (or `emptyValue`/`prefix+suffix` on an empty stream) at close time.

`options` accepts:

- `prefix`, `suffix`, `separator`, `emptyValue` &mdash; same semantics as [stringerStream](#jsonlstringerstreamjs).
- `replacer`, `space` &mdash; same semantics as `JSON.stringify()`.
- `strategy` / `readableStrategy` / `writableStrategy` &mdash; Web Streams `QueuingStrategy` options (`strategy` is shorthand for both sides; per-side wins).

Returns a `TransformStream<T, string>` &mdash; usable directly in a `/web` chain or via `pipeThrough()`.

<!-- markdownlint-disable-next-line no-duplicate-heading -->

## Examples

```js
// const {stringerWebStream} = require('stream-chain/jsonl/stringerWebStream.js');

import chain from 'stream-chain/web';
import stringerWebStream from 'stream-chain/jsonl/stringerWebStream.js';

const c = chain([
  // produce objects ...
  stringerWebStream()
]);
c.readable.pipeTo(destination);
```

# Factory-bundled entries

The modules above keep the substrates in separate files (`parser.js` is browser-safe; `parserStream.js` pulls in `node:stream`). If you'd rather have **one factory that carries the adapters as methods** &mdash; `jsonlParser.asStream(options)` / `jsonlParser.asWebStream(options)` &mdash; import a substrate-flavored entry:

| Import                                | `factory()` returns   | `.asStream`   | `.asWebStream`        |
| ------------------------------------- | --------------------- | ------------- | --------------------- |
| `stream-chain/node/jsonl/parser.js`   | gen chain             | Node `Duplex` | Web pair              |
| `stream-chain/web/jsonl/parser.js`    | gen chain             | &mdash;       | Web pair              |
| `stream-chain/node/jsonl/stringer.js` | Node `Transform`      | itself        | Web `TransformStream` |
| `stream-chain/web/jsonl/stringer.js`  | Web `TransformStream` | &mdash;       | itself                |

The Node entries attach `.asStream`; the Web entries omit it (and never import `node:stream`), so they stay browser-safe. Each entry also re-exports the raw `jsonlParser` per-line factory; the parser option type is `JsonlParserOptions`, the item type `JsonlItem`, the stringer option type `JsonlStringerOptions`. A `checkErrors?: boolean` option is accepted on the parser as a documented no-op (the default path already throws on bad lines).

```js
import jsonlParser from 'stream-chain/node/jsonl/parser.js';
import jsonlStringer from 'stream-chain/node/jsonl/stringer.js';

const dup = jsonlParser.asStream(); // Node Duplex: text in, {key, value} out
const web = jsonlStringer.asWebStream(); // Web TransformStream: objects in, JSONL text out
```

Two curated barrels bundle a substrate's pair under their canonical names:

```js
import {jsonlParser, jsonlStringer} from 'stream-chain/node/jsonl';
import {jsonlParser, jsonlStringer} from 'stream-chain/web/jsonl';
```

### Migrating from stream-json

stream-json's JSONL is a re-export of stream-chain's and is deprecated. Swap the import specifier &mdash; the call sites (`jsonlParser.asStream()`, etc.) are unchanged:

| stream-json                         | stream-chain                          |
| ----------------------------------- | ------------------------------------- |
| `stream-json/core/jsonl/parser.js`  | `stream-chain/jsonl/parser.js` (pure) |
| `stream-json/jsonl/parser.js`       | `stream-chain/node/jsonl/parser.js`   |
| `stream-json/web/jsonl/parser.js`   | `stream-chain/web/jsonl/parser.js`    |
| `stream-json/jsonl/stringer.js`     | `stream-chain/node/jsonl/stringer.js` |
| `stream-json/web/jsonl/stringer.js` | `stream-chain/web/jsonl/stringer.js`  |

# File-edge composites

For local file workloads, `jsonl/file/parser.js` and `jsonl/file/stringer.js` compose the JSONL parser / stringer with `node:fs/promises`-backed block I/O into a single fused `gen([...])` pipeline. Skipping the per-chunk Transform/Writable boundaries that a `fs.createReadStream -> parserStream -> ... -> stringerStream -> fs.createWriteStream` arrangement crosses makes round-trip workloads substantially faster.

These are Node-only &mdash; they import `node:fs/promises` and `node:string_decoder`.

## `jsonl/file/parser.js`

`parseFile([options])` returns a `gen()` pipeline shaped as `(path) => AsyncGenerator<{key, value}>`. Internally it composes the [`asyncBlockReader`](#asyncblockreader) async generator with `lines()` and the raw `jsonlParser()`. The reader already decodes the bytes, so the parser's `fixUtf8Stream()` front is left out.

`options` recognizes:

- `readBlockSize` (number, default: 65536) &mdash; block size in bytes for `fileHandle.read()`.
- `ignoreBOM` (boolean, default: `false`) &mdash; keep a byte-order mark at the start of the file.
- All parser options (`reviver`, `ignoreErrors`, `errorIndicator`) &mdash; forwarded to the underlying [`jsonlParser()`](#jsonlparserjs).

Drive the pipeline with [`pipe(...)`](./utils#utilspipejs) so the parser's flushable runs its end-of-input flush (otherwise the last line of a file without a trailing newline is held in the line buffer and never emitted), then iterate or [`drain(...)`](./utils#utilsdrainjs):

```js
import {pipe} from 'stream-chain/utils/pipe.js';
import {drain} from 'stream-chain/utils/drain.js';
import parseFile from 'stream-chain/jsonl/file/parser.js';

// Iterate records:
for await (const {key, value} of pipe(parseFile())('input.jsonl')) {
  console.log(key, value);
}

// Or sum-and-count with an in-pipeline reducer:
let count = 0;
let sum = 0;
const c = pipe(parseFile(), r => {
  ++count;
  sum += r.value.amount;
});
await drain(c('input.jsonl'));
```

## `jsonl/file/stringer.js`

`stringerToFile(path, [options])` returns a `gen()` pipeline shaped as `(value) => AsyncGenerator<never>` &mdash; the terminal sink for a chain. Internally it composes the function-form [`stringer()`](#jsonlstringerjs) with the [`asyncBlockWriter`](#asyncblockwriter) flushable.

`options` recognizes:

- `writeBlockSize` (number, default: 1 MB) &mdash; buffered block size before issuing a `fileHandle.write()`.
- All stringer options (`prefix`, `suffix`, `separator`, `emptyValue`, `replacer`, `space`) &mdash; forwarded to the underlying [`stringer()`](#jsonlstringerjs).

The writer's `final()` runs on flush (when `none` propagates through the pipe) and is what closes the file handle, so the chain MUST be driven through [`pipe(...)`](./utils#utilspipejs):

```js
import {pipe} from 'stream-chain/utils/pipe.js';
import {drain} from 'stream-chain/utils/drain.js';
import parseFile from 'stream-chain/jsonl/file/parser.js';
import stringerToFile from 'stream-chain/jsonl/file/stringer.js';

// Strip the {key, value} envelope, write values back as plain JSONL:
const c = pipe(parseFile(), r => r.value, stringerToFile('output.jsonl'));
await drain(c('input.jsonl'));
```

If the pipeline ends without the flush (another stage throws, an early `break`), the pipeline closes the file without writing the buffered tail. A `stop` before the sink is a clean end: the sink is flushed, so the lines it buffered reach the file. The returned function also has a `close()` method that does the same; it does nothing after a clean flush. Call it yourself when you drive the sink some other way, or when something outside the pipeline can fail while it is suspended:

```js
const sink = stringerToFile('output.jsonl');
try {
  await drain(pipe(parseFile(), r => r.value, sink)('input.jsonl'));
} finally {
  await sink.close();
}
```

## Supporting helpers

- [`asyncBlockReader`](./utils#utilsasyncblockreaderjs) &mdash; `(options) => (path) async-yields UTF-8 string blocks` via `fs/promises.open` + `StringDecoder`.
- [`asyncBlockWriter`](./utils#utilsasyncblockwriterjs) &mdash; `(path, options)` flushable that buffers string fragments into fixed-size blocks via `fileHandle.write` and closes the handle on flush; when the pipeline ends without a flush, the pipeline releases the handle through the writer's `close()`.
- [`pipe`](./utils#utilspipejs) &mdash; one-shot single-value driver that runs the chain on a value and then flushes with `none`.
- [`drain`](./utils#utilsdrainjs) &mdash; awaits an async iterable and returns its last yielded value (typically `undefined` for sink-terminated chains).
