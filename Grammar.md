```ebnf 
Command ::= ExitCommand | SymbolsCommand | ExplainCommand | LetCommand | ExpressionCommand

ExitCommand ::= "#exit"
SymbolsCommand ::= "#symbols"
ExplainCommand ::= "#explain" FunctionOrExpression
LetCommand ::= Identifier ":" FunctionOrExpression
ExpressionCommand ::= FunctionOrExpression

FunctionOrExpression ::= Expression | Function

Expression ::= Equality

Equality ::= Comparison ( ( '!=' | '==' ) Comparison )*
Comparison ::= Addition ( ( ">" | ">=" | "<" | "<=" ) Addition )* 

Addition ::= Multiplication ( ( "-" | "+" ) Multiplication )*
Multiplication ::= _Unary ( ( "/" | "*" ) _Unary )*
_Unary ::= ( '!'* | '-'+) Primary

/** Feature: String data type
				   | STRING 
*/

Primary ::= Number | Boolean | Identifier | FunctionCall | "(" Expression ")"    

Number         ::= [0-9]+('.'[0-9]+)?
Boolean        ::= "true" | "false"
Identifier     ::= [a-zA-Z_][0-9a-zA-Z_]*
FunctionCall   ::= Identifier "(" ( ")" | FunctionOrExpression ( ',' FunctionOrExpression )* ")" )

Function      ::= "(" (Parameter ("," Parameter)* )? ")" "->" Expression

Parameter ::= Identifier ":" Type
Type ::= "Number" | "Boolean"
```

**Note**: Rules starting with `_` are not implemented yet. Instead, the grammar currently takes a shortcut through them to the next implemented rule.