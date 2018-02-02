## Recursive ##

    fibonacci: (n: Number) ->
      if(n < 2, 1, fibonacci(n - 1) + fibonacci(n - 2))

## Iterative ##

    fibonacci: (n: Number) ->
      [1..n].reduce(
        [1, 1],
        (n0, acc)
          -> if(n0 < 2, acc, [acc[1], acc[0] + acc[1]])
      )[1]

## Reduce syntax ##
    reduce: <T, A>(#self: Sequence<T>, initial: A, functor: (n: T, acc: A) -> A) -> A;

	let result = initial;
	for (const n of #self) {
		result = functor(n, result);
	}
	return result;

## If syntax ##

    Function<<T>(Boolean, T, T) -> T>
    Function<(Boolean, Number, Number) -> Number>