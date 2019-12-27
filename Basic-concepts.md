Verbol is programming language with a somehow free syntax that aims at providing human-readable source code.

Verbol is strongly typed and imperative with a twist.

Thus a Verbol program is constituted of a list of instructions.
All instructions have a value and must end with a single point.

An instruction is in the form :

    <instruction> ::= <expression> <on-clauses> <else-clause> "." <whitespace>

with

    <on-clauses> ::= "on" <expression> <expression> <on-clauses> | ""
    <else-clause> ::= "else" <expression> | ""
    <expression> ::= <single-value> | <composite-value>
    <single-value> ::= <constant> | <variable>
    <composite-value> ::= <block> | <verb> | <function> | <group> | <tuple> | <list> | <array> | <range>
    <block> ::= "{" <instructions> "}"
    <instructions> ::= <instruction> <instructions> | ""
        
  