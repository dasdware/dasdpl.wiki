# Existing types #
- `Number`: Any decimal number (integer or floats).

# Planned types #
- `Boolean`: A binary value that can be either `true` or `false`.
- `Sequence<T>`: An array of discrete values of the same type `T`.
- `Character`: A single character value.
- `String`: A sequence of `Character`s. Implicitely convertible to a `Sequence<Character>`.
- `Function`: A parameterized Expression that yields a value from a set of parameters. Described as `(TParam1, TParam2, ... TParamN) -> TResult`. Functions can be generalized with parameter and result types: `if: <T>(Boolean, T, T) -> T`. See more detailed information in [[Functions|Functions]].