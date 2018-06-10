```ebnf    
Expression     ::= _Equality

_Equality      ::= _Comparison ( ( '<>' | '=' ) _Comparison )*
_Comparison    ::= Addition ( ( ">" | ">=" | "<" | "<=" ) Addition )* 

Addition       ::= Multiplication ( ( "-" | "+" ) Multiplication )*
Multiplication ::= _Unary ( ( "/" | "*" ) _Unary )*
_Unary         ::= ( '!' | '-' )* Primary

/** Feature: String data type
				   | STRING 
*/
/** Feature: Boolean data type
				   | "false"
                       | "true"
    */
Primary        ::= Number
                 | Identifier
                 | FunctionCall
                 | "(" Expression ")"    

Number         ::= [0-9]+('.'[0-9]+)?
Identifier     ::= [a-zA-Z_][0-9a-zA-Z_]*
FunctionCall   ::= Identifier "(" ( ")" | Expression ( ',' Expression )* ")" ) 
```

**Note**: Rules starting with `_` are not implemented yet. Instead, the grammar currently takes a shortcut through them to the next implemented rule.