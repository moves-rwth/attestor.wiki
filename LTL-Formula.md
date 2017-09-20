For formulating the program specification attestor supports LTL formulae (which are then transformed into positive normal form). They are build from the following grammar (given in BNF):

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
<atomicprop> ::= "{" "tree" "}"
	    | "{" "btree" "}"
	    | "{" "sll" "}"
	    | "{" "dll" "}"
	    | "{" "visited" "}"
	    | "{" "visited(" <variable> ")" "}"
	    | "{" "identicNeighbours" "}"
	    | "{" "isReachable(" <variable> "," <variable> ")" "}"
	    | "{" "isReachable(" <variable> "," <variable> "," <selectorList> ")" "}"
	    | "{" "terminated" "}"
	    | "{" <varSel> " == " <varSel> "}"
	    | "{" <varSel> " != " <varSel> "}"
```

where <variable> is a Java program variable, i.e. build from lower- and upper-case letters, numbers, "_" and "$", <selectorList> is a []-enclosed comma-seprated list of fields and <varSel> is either a variable or a field reference <variable>"."<variable>.

We describe the atomic propositions in detail:
 - ```tree```, the heap consists of a tree only
 - ```btree```, the heap consists of a binary tree only 
 - ```sll```, the heap consists of a singly-linked list only
 - ```dll```, the heap consists of a doubly-linked list only
 - ```visited```, all heap objects have been visited
 - ```visitedBy( <variable> )```, all heap objects have been visited by the specified variable
 - ```identicNeighbours```, the neighbourhood of each heap object is preserved
 - ```isReachable( <variable> , <variable> )```, the second variable is reachable (by following arbitrary fields) from the first one
- ```isReachable( <variable> , <variable>, <selList> )```, the second variable is reachable from the first one by following  fields from <selList> only
 - ```terminated```, the current state is final
 - ```<variable> == <variable>``` (```<variable> != <variable>```), the specified variables refer to the same (a different) object
