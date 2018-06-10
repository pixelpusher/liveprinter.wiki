# parsing

A quick look at parsing and parser generators.

- [*Acorn*](https://github.com/acornjs/acorn): a small, fast Javascript parser. Returns an [ESTree](https://github.com/estree/estree).

- [*Peg.js*](https://pegjs.org/): a generic parser generator implemented in Javascript. taking a [parsing expression grammar](https://en.wikipedia.org/wiki/Parsing_expression_grammar). It can crank out a parser in Javascript source form (reminiscent of [Lex](https://en.wikipedia.org/wiki/Lex_(software)) and [Yacc](https://en.wikipedia.org/wiki/Yacc), or can return a generated parser object. The input grammar does not distinguish lexical analysis from parsing proper (c.f. Lex and Yacc).

- [*Instaparse*](https://github.com/Engelberg/instaparse) (Clojure / ClojureScript): Much like Peg.js, works inline. There's no reduction code in the grammar; instead, Instaparse outputs a simple parse tree built from keywords derived from the names of the grammar non-terminals, which would need to be processed further.
