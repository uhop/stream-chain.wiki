*TBD: this is the 2.x version. It should be updated for the 3.x version.*

*(Since 2.2.0)*

`comp()` chains functions provided as arguments and wraps the result in a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream. Functions in a list are efficiently wired together without using streams making the whole construct more performant.

The current version of `comp()` is based on [asFun()](./utils:-asFun()).

The better alternative to `comp()` is [gen()](./utils:-gen()). Please consider using it if you target Node 10 and up. In general, both `gen()` and `comp()` are designed to be drop-in replacements of each other.

# Factory function: `comp(...fns)`

This function takes functions (including asynchronous functions, generators, and asynchronous generators), filters out all falsy values, and if the resulting array is not empty connects them together and wraps them in a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream. Otherwise, it returns `null`.

Special values described in [Chain](./Chain) are recognized:

* [none](./Chain#none)
* [final(value)](./Chain#finalvalue)
* [many(array)](./Chain#manyarray)

The final value will be sanitized according to rules defined in [Chain.sanitize()](./Chain#sanitizevalue-stream).

# Examples

A trivial example:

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

More contrived example:

```js
const family = chain([
  comp(
    async person => {
      // add supplimental information
      const extra = await getExtraDataFromDB(person.id);
      if (!extra) return none; // skip if not present
      return Object.assign(person, extra);
    },
    person => {
      // construct a full legal name:
      person.legalName = [
        person.firstName,
        person.middleName,
        person.lastName
      ].filter(name => name).join(' ');
      return person;
    },
    async function*(person) {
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
    }
  ),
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
