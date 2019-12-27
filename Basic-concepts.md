Verbol is programming language with a somehow free syntax that aims at providing human-readable source code.

Verbol is strongly typed and imperative with a twist.

Thus a Verbol program is constituted of a list of instructions.
All instructions have a value and must be separated by a single point.

A program is in the form :

    <instructions> ::= <expression> "." <whitespace> <instructions> | ""

with

    <expression> ::= <expression> <on-clauses> <else-clause>
                   | <single-value> 
                   | <composite-value>
    <on-clauses> ::= "on" <expression> <expression> <on-clauses> | ""
    <else-clause> ::= "else" <expression> | ""
    <single-value> ::= <constant> | <variable>
    <composite-value> ::= <block> | <verb> | <function> | <group> | <tuple> | <list> | <array> | <range>
    <block> ::= "{" <instructions> "}"
        
  