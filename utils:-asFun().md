*(Since 2.2.0)* It is a utility to build pipelines from a list of functions (including asynchronous ones, generators, and asynchronous generators) bypassing the streaming framework and packaging it as an asynchronous function, which can work on Node 8 and up.

If your target is Node 10 and up, you may consider [asGen()](./utils:-asGen()), which wraps everything in an asynchronous generator.

# `asFun(...fns)`

# Static properties

The following static properties are available:

* `next(value, fns, index, push)`

All of them are documented below.

Additionally, the following properties are imported from [defs](./defs) module:

* `none`,
* `final(value)`,
* `isFinal(value)`,
* `getFinalValue(value)`,
* `many(array)`.
* `isMany(value)`,
* `getManyValues(value)`

Presently all these properties are documented in [defs](./defs).

## `next(value, fns, index, push)`