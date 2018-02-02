## Function bascis ##
A function is a parameterized expression that can yield different values for different parameters.

For example, the function

    (x: Number, y: Number) -> x + y

yields the sum of its arguments. At this point, the function is anonymous and can be referred to only via the last evaluation result expression `#`. But it can be bound to a symbol using the let command:

    sum: (x: Number, y: Number) -> x + y

## Calling functions ##

Once a function is bound to a symbol, it can be called:

    sum(1, 2) // yields 3
    result: sum(1, 2) // binds Number<3> to Symbol<result>

## Applying functions partially (currying) ##

If not all arguments are given to a function call, the expression yields a function which retrieves the remaining parameters:

    add2: sum(2) // yields Function<(Number) -> Number>
    add2: (y) -> sum(2, y) // is the same as above

The placeholder `_` can be used to bind arguments other than the first.

    add2: sum(_, 2) // yields Function<(Number) -> Number> 
    add2: (x) -> sum(x, 2) // is the same as above

## Generalizing functions ##

Functions can be generalized by varying argument types:

    if: <T>(Boolean, T, T) -> T // Can be called as long as arguments #2 und #3 are of the same type
                                // Result will be of that one type, too