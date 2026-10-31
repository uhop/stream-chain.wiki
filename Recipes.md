<!-- markdownlint-disable first-line-heading -->

These recipes solve common tasks with a few lines of your own code around `stream-chain`. For the ideas behind the library, see [Concepts](./Concepts); for more examples of pipelines, see [Intro by examples](./Intro).

# Process a fetched response with Web Streams

`stream-chain/web` builds chains from native Web Streams and has no Node.js dependency, so the same code runs in browsers, Deno, Bun, and Node.js. The following example reads a [JSON Lines](https://jsonlines.org/) file from a server, keeps the orders over 100, and logs them:

```js
import chain from 'stream-chain/web';
import parser from 'stream-chain/jsonl/parser.js';

const response = await fetch('https://example.com/orders.jsonl');

const pipeline = chain([
  response.body,
  parser(),
  ({value}) => (value.total > 100 ? value : chain.none)
]);

await pipeline.readable.pipeTo(
  new WritableStream({
    write(order) {
      console.log(order.id, order.total);
    }
  })
);
```

`response.body` is a `ReadableStream` of bytes, so it goes first as the source of the chain. A network chunk can end in the middle of a line or a character; `parser()` decodes the bytes as UTF-8, splits them into lines, and emits a `{key, value}` record for each line. The last stage returns `chain.none` to drop an order.

The default `stream-chain` import accepts `response.body` as its first item too, and adapts it to a Node stream.

How you import the package depends on the runtime:

- **Node.js, Bun, or a bundler** &mdash; import it as shown.
- **Deno** &mdash; add the `npm:` prefix: `import chain from 'npm:stream-chain@4/web';`.
- **A browser without a build step** &mdash; map the package to a CDN with an import map. The first entry maps the `stream-chain/web` entry point, and the second maps module paths such as `stream-chain/jsonl/parser.js`:

  ```html
  <script type="importmap">
    {
      "imports": {
        "stream-chain/web": "https://cdn.jsdelivr.net/npm/stream-chain@4/src/web/index.js",
        "stream-chain/": "https://cdn.jsdelivr.net/npm/stream-chain@4/src/"
      }
    }
  </script>
  ```

For more information, see [chain()](<./chain()>) and [JSONL](./jsonl).

# Parse a Server-Sent Events stream

A server that streams its results, like an LLM API, often sends them as [Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html) (SSE): blocks of `field: value` lines, each block ended by a blank line. The browser's `EventSource` sends only `GET` requests without custom headers, so it can't call most of these APIs. `fetch()` can, and a chain parses the body.

The following code imports the helpers and defines `sseEvents()`. It creates a stage that collects lines into events by the parsing rules of the standard, and returns an event as a `{type, data, id}` object at each blank line:

```js
import chain from 'stream-chain/web';
import fixUtf8Stream from 'stream-chain/utils/fixUtf8Stream.js';
import lines from 'stream-chain/utils/lines.js';

const sseEvents = () => {
  let type = '',
    data = [],
    id = '';
  return line => {
    if (!line) {
      if (!data.length) {
        type = '';
        return chain.none;
      }
      const event = {type: type || 'message', data: data.join('\n'), id};
      type = '';
      data = [];
      return event;
    }
    if (line.startsWith(':')) return chain.none;
    const colon = line.indexOf(':');
    const field = colon < 0 ? line : line.slice(0, colon);
    let value = colon < 0 ? '' : line.slice(colon + 1);
    if (value.startsWith(' ')) value = value.slice(1);
    if (field === 'event') type = value;
    else if (field === 'data') data.push(value);
    else if (field === 'id' && !value.includes('\0')) id = value;
    return chain.none;
  };
};
```

The following pipeline sends a request, parses the events, and ends at the `[DONE]` message that some APIs send last:

```js
const response = await fetch('https://example.com/v1/completions', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({prompt: 'Hello', stream: true})
});

const pipeline = chain([
  response.body,
  fixUtf8Stream(),
  lines(),
  sseEvents(),
  event => (event.data === '[DONE]' ? chain.stop : JSON.parse(event.data))
]);

await pipeline.readable.pipeTo(
  new WritableStream({
    write(message) {
      console.log(message);
    }
  })
);
```

`fixUtf8Stream()` decodes the bytes, and `lines()` splits the text on LF or CRLF, even when a network chunk ends inside a character or a line ending. A stream that ends its lines with a bare CR, which the standard also allows, needs a different splitter.

`sseEvents()` skips comment lines, which servers send to keep a connection open. It joins the `data` lines of one event with a newline, keeps the last `id` for later events as `EventSource` does, and ignores `retry`, the reconnection delay that only a reconnecting client uses. An event still incomplete when the stream ends is dropped, as the standard requires. Returning `chain.stop` at `[DONE]` ends the stream.

For more information, see [fixUtf8Stream()](./utils#utilsfixutf8streamjs), [lines()](./utils#utilslinesjs), and [stop](./defs#stop).

# Feed a custom stream into a chain

`chain()` takes functions and native streams. A source of any other kind needs a wrapper first: an async iterable, or an object that has the methods of a `ReadableStream` without being one. In the following examples, `source` is that object.

If the source is an async iterable, wrap it with `readableFrom()` for the default `stream-chain` import:

```js
import chain from 'stream-chain';
import readableFrom from 'stream-chain/utils/readableFrom.js';

const pipeline = chain([readableFrom({iterable: source}), x => x * 10]);
```

The `stream-chain/web` version uses `readableWebStreamFrom()`:

```js
import chain from 'stream-chain/web';
import readableWebStreamFrom from 'stream-chain/utils/readableWebStreamFrom.js';

const pipeline = chain([readableWebStreamFrom(source), x => x * 10]);
```

Both adapters treat the values they read like the outputs of a stage: `none`, `null`, and `undefined` are dropped, `stop` ends the stream, and `many()` emits several values. For more information, see [utils](./utils#utilsreadablefromjs).

If the source has a `getReader()` method but no async iterator, wrap its reader in a native `ReadableStream`. The result works with both `stream-chain` and `stream-chain/web`:

```js
const toReadableStream = source => {
  const reader = source.getReader();
  return new ReadableStream({
    async pull(controller) {
      const {done, value} = await reader.read();
      if (done) {
        controller.close();
      } else {
        controller.enqueue(value);
      }
    },
    cancel(reason) {
      return reader.cancel(reason);
    }
  });
};

const pipeline = chain([toReadableStream(source), x => x * 10]);
```

The wrapper takes the reader of the source, which locks the source: nothing else can read it after that. Canceling the wrapper cancels that reader.

A chain from `stream-chain/core` needs no wrapper, because it takes any iterable or async iterable as its input:

```js
import chain from 'stream-chain/core';

const pipeline = chain([x => x * 10]);

for await (const value of pipeline(source)) {
  console.log(value);
}
```
