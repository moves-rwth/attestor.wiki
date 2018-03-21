Specifications in Attestor are written as logical formulas in [[linear temporal logic|Glossary#Glossary#linear-temporal-logic]] for a set of [[atomic propositions|Glossary#atomic-proposition]] which is specialized for analyzing pointer programs. A specification is passed to Attestor via the command-line option `--model-checking` ([[link|Command-Line-Options#--model-checking--mc-ltl_formula]]).

# Syntax

The syntax of formulas accepted by Attestor is given by the following context-free grammar:

```
<ltlform> ::= <stateform> 
		| "X" <ltlform>
                | "G" <ltlform>
                | "F" <ltlform>
		| <term>
		| "(" <ltlform> "U" <ltlform> ")"
		| "(" <ltlform> "R" <ltlform> ")"
                | "(" <ltlform> "->" <ltlform> ")"
	
<stateform> ::= "!" <ltlform> 
		| "(" <ltlform> "&" <ltlform> ")"
		| "(" <ltlform> "|" <ltlform> ")"
<term> ::= "true"
	        | "false"	
		| <atomicprop>
```

Supported atomic propositions <atomicprop> are

```
<atomicprop> ::= "{" "L(" <NT> ")" "}"
	    | "{" "visited" "}"
	    | "{" "visited(" <variable> ")" "}"
	    | "{" "identicNeighbours" "}"
	    | "{" "isReachable(" <variable> "," <variable> ")" "}"
	    | "{" "terminated" "}"
	    | "{" <var> " == " <var> "}"
	    | "{" <var> " != " <var> "}"
```

where `<variable>` is a Java program variable, i.e. built from lower- and upper-case letters, numbers, "_" and "$", `<selectorList>` is a []-enclosed comma-separated list of fields and `<var>` is a variable, possibly followed a sequence of fields and `<NT>` is the identifier of a nonterminal defined in the input graph grammar.

We describe the atomic propositions in detail:
 - ```L( <NT> )```, the heap consists of a shape contained in the language of the nonterminal only
 - ```visited```, all heap objects have been visited
 - ```visited( <variable> )```, all heap objects have been visited by the specified variable
 - ```identicNeighbours```, the neighbourhood of each heap object is preserved
 - ```isReachable( <variable> , <variable> )```, the second variable is reachable (by following arbitrary fields) from the first one
 - ```terminated```, the current state is final
 - ```<variable> == <variable>``` (```<variable> != <variable>```), the specified variables refer to the same (a different) object

# Examples
