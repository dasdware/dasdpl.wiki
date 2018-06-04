    Expression     ::= Addition       
    
    /** Next features: comparisons (need boolean data type 
    Equality       ::= Comparison ( ( '<>' | '=' ) Comparison )*
    Comparison     ::= Addition ( ( ">" | ">=" | "<" | "<=" ) Addition )* 
    */
    
    Addition       ::= Multiplication ( ( "-" | "+" ) Multiplication )*
    Multiplication ::= Unary ( ( "/" | "*" ) Unary )*
    Unary          ::= ( "!" | "-" ) Unary | Primary
    
    /** Feature: String data type
                       | STRING 
    */
    /** Feature: Boolean data type
                       | "false"
                       | "true"
    */
    
    FunctionCall ::= "IDENTIFIER" "(" ( ")" | Expression ( ',' Expression )* ")" ) 
    
    Primary        ::= "NUMBER"
                       | "IDENTIFIER"
                       | FunctionCall
                       | "(" Expression ")"    