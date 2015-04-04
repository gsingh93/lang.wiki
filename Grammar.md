EBNF of grammar:
```
program := { func_decl }

func_decl := type ident '(' [ arg_list ] ')' block
type := 'int' | 'string' | ident
arg_list := variable { ',' variable }
variable := type ident

block := { stmt }
stmt := decl_stmt | expr_stmt | return_stmt | assign_stmt
decl_stmt := variable '=' expr ';'
expr_stmt := expr ';'
return_stmt := 'return' expr ';'
assign_stmt := ident '=' expr ';'

expr := ident | num | 'true' | 'false' | bin_expr
num := digit { digit }
bin_expr := expr op expr
op = '+' | '-' | '*' | '/'
```