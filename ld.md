# Language Design
check the Language Design Issue stream for ideas.

Basic Skeleton: from Figure Language

The following is an abstract grammar defining the FIGURE language. Terminals are shown in bold font and nonterminals in italics. Literal characters are given in single quotes. Parentheses ( and ) indicate grouping when needed. Square brackets [ and ] enclose optional items. Vertical bars | separate alternatives.
```
figure : (fig) id ‘{‘ stmt_list ‘}’

stmt_list : stmt  [ ‘;’  stmt_list]

stmt : 
 range_stmt
 | plotting_stmt
 | assign_stmt
 | subplot

plotting_stmt : (id ‘˂-’ ‘func’ id) attr_list

range_stmt : (number ‘to’ number) attr_list

attr_list : ‘[‘ [a_list] ‘]’ 

a_list : (id  ‘=’  id) [ ‘,’  a_list]

assign_stmt : id ‘˂-’ function 

subplot : ‘subplot’ id ‘{‘ stmt_list ‘}’

In below, [ ] shows range and ? shows optional items.

number : (-|+)([0-9]*[.])?[0-9]+

id : [A-Za-z0-9_]

function : [A-Za-z0-9] | (+|-|*|^|/) | ‘(‘ | ‘)’ 
```