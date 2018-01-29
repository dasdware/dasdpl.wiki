# Fibonacci syntax example #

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
