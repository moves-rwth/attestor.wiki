For formulating the program specification attestor supports LTL formulae in positive normal form. They are build from the following grammar (given in BNF):

```
<ltlform> ::= <stateform> 
		| "X" <ltlform>
		| <term>
		| "(" <ltlform> "U" <ltlform> ")"
		| "(" <ltlform> "R" <ltlform> ")"
	
<stateform> ::= "!" <atomicprop> 
		| "(" <ltlform> "&" <ltlform> ")"
		| "(" <ltlform> "|" <ltlform> ")"
<term> ::= "true"
	        | "false"	
		| <atomicprop>
```

Supported atomic propositions <atomicprop> are

```
<atomicprop> ::= "{" "tree" "}"
	    | "{" "btree" "}"
	    | "{" "sll" "}"
	    | "{" "dll" "}"
	    | "{" "visited" "}"
	    | "{" "visitedBy(" <variable> ")" "}"
	    | "{" "identicNeighbours" "}"
	    | "{" "isReachable(" <variable> "," <variable> ")" "}"
	    | "{" "isReachable(" <variable> "," <variable> "," <selectorList> ")" "}"
	    | "{" <varSel> " == " <varSel> "}"
	    | "{" <varSel> " != " <varSel> "}"
```

where <variable> is a Java program variable, i.e. build from lower- and upper-case letters, numbers, "_" and "$" and <varSel> is either a variable or a field reference <variable>"."<variable>.

We describe the atomic propositions in detail:
 - tree
 - btree
 - sll
 - dll
 - visited
 - visitedBy
 - identicNeighbours
 - isReachable
 - == and !=

