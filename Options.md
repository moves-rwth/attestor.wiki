Here you can find a description of all available options for attestor.

## Options concerning analyis abort
The following options limit the size of the stateSpace and the individual states. If this size is exeeded the 
analysis will abord to avoid spoiling computation time on a non-terminating analysis. 
If the size is exceeded it is often the case, that the grammar is not capable of abstracting the 
generated states sufficiently. However, the thresholds might need to be enlarged for larger case studies.
 * ```"maximalStateSpace" : INT_VALUE```, **default: 3000**
  The analysis aborts with an error message after the number of states in the state space exceeds the specified value.
 * ```"maximalHeap" : INT_VALUE```, **default: 50**
 The analysis aborts with an error message after the of one state exceeds the specified value.

## Options concerning analysis precision
In general, attestor tries to keep the states as small as possible by abstracting parts of the heap using the grammar
and only keeping those nodes referenced by variables concrete.
For some case studies however, this is not precise enough. Consider the following example:
```java
    if( x.next == null ) 
        // doSomething at the end of the list
```
If attestor abstracts the selector from x to null after the if-statement and then materializes it
again to a non-empty list, the analysis probably generates a false negative.
Attestor therefore provides the possibility to keep all selectors from variable-referenced nodes even
when canonicalizing. 

The following options give you some possibilities to regulate this:
 * ```"abstractionDistance" : INT_VALUE```, **default: 0**
 This value specifies the size of the neighbourhood of each variable, that is *not* considered for abstraction. A value of 1 e.g. means, that the subgraph reachable in 1 step from a variable, is not abstracted.
 * ```"aggressiveNullAbstraction" : BOOL_VALUE```, **default: true**
 Specifies whether the neighbourhood (reachable in as many steps as specified by ```abstractionDistance```)  of ```null``` not considered for abstraction is set to 0 (regardless of the ``àbstractionDistance```value).
* ```aggressiveAbstractionThreshold : INT_VALUE```, **default: 13**, Once a state of this size is reached, the ```abstractionDistance``` for this state is set to 0.
 * ```stateSpacePostProcessing : BOOL_VALUE```, **default: true**, Specifies whether final heap states are collapsed in an advanced way, i.e. by checking if one covers another (w.r.t. their language).

## Options concerning the type of grammar
Attestor supports different variants of grammars. The following options let you specify what you need for your case study:
* ```"indexedMode" : BOOL_VALUE```, **default: false**
 If this option in enabled, analysis will additionally consider the index of nonterminals. Note that running attestor in the indexed mode can handle both indexed and non-indexed nonterminals, but causes some overhead. For an example of a case study running in indexed mode see the [AVL tree case study](https://github.com/moves-rwth/attestor-examples/tree/master/avltree).
 * ```collapseRules : BOOL_VALUE```, **default: true**, Specifies whether external nodes of rules are allowed to be  collapsed before applying abstraction.

## Options concerning the heap organisation
Attestor has the possibility to clean the heap during analysis. In general, turning them on can considerably shrink 
the generated heaps, but it might make it more difficult to follow the execution of the program through the stateSpace.
 * ```"garbageCollection" : BOOLEAN_VALUE```, **default: false**
  If this option is set to true, the state space generation performs garbage collection. That is, all nodes and attached edges that are not reachable by any program variable are deleted. Furthermore, the atomic proposition "garbage collected" will be added to each state in which at least one unreachable node has been deleted. 
 * ```"removeDeadVariables" : BOOL_VALUE```, **default: true**
 If this option is enabled, dead variables are automatically removed from the heap.
 
 

