# Tooling

most probable choices we had:
 - PLY/SLY
 - Lark:- using this(see reasons and references below)
 - ANTLR

***

Using Lark:
 - analysis opportunities: have a flag for Earley and LALR(1) algorithm, others restrict themselves to one algorithm
 - using pypy as the final python interpreter rather than the default CPython interpreter for added speed
 - Have chosen to not have any embedded actions and use a completely modal (parse then execute) interface.
 > - Have embedded actions only for analysis: i.e. only processing meta stuff; use Transformers otherwise (parse tree to code): Not Possible for Earley

<https://github.com/lark-parser/lark>