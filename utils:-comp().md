*(Since 2.2.0)*

`comp()` chains functions provided as arguments and wraps the result in a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream. Functions in a list are efficiently wired together without using streams making the whole construct more performant.