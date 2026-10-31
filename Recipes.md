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
