    toStringImpl: (n: Number) ->
    	if(n > 0,
		toStringImpl(n div 10) + "0123456789"[n % 10],
		""
	)

    toString: (n: Number) -> 
	if(n < 0,
		"-" + toStringImpl(-n),
		toStringImpl(n)
	)