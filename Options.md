The following options are available for attestor:

 * ```"garbageCollection" : BOOLEAN_VALUE```, **default: false**
  If this option is set to true, the state space generation performs garbage collection. That is, all nodes and attached edges that are not reachable by any program variable are deleted. Furthermore, the atomic proposition "garbage collected" will be added to each state in which at least one unreachable node has been deleted. 
 * ```"maximalStateSpace" : INT_VALUE```, **default: 3000**
  The analysis aborts with an error message after the number of states in the state space exceeds the specified value.
 * ```"maximalHeap" : INT_VALUE```, **default: 50**
 The analysis aborts with an error message after the of one state exceeds the specified value.
 * ```"abstractionDistance" : INT_VALUE```, **default: 0**
 This value specifies the size of the neighbourhood of each variable, that is *not* considered for abstraction. A value of 1 e.g. means, that the subgraph reachable in 1 step from a variable, is not abstracted.
 * ```"aggressiveNullAbstraction" : BOOL_VALUE```, **default: true**
 Specifies whether the neighbourhood (reachable in as many steps as specified by ```abstractionDistance```)  of ```null``` not considered for abstraction is set to 0 (regardless of the ``àbstractionDistance```value).
 * ```"removeDeadVariables" : BOOL_VALUE```, **default: true**
 If this option is enabled, dead variables are automatically removed from the heap.
 * ```"indexedMode" : BOOL_VALUE```, **default: false**
 If this option in enabled, analysis will additionally consider the index of nonterminals. Note that running attestor in the indexed mode can handle both indexed and non-indexed nonterminals, but causes some overhead. For an example of a case study running in indexed mode see the [AVL tree case study](https://github.com/moves-rwth/attestor-examples/tree/master/avltree).
 * ```aggressiveAbstractionThreshold : INT_VALUE```, **default: 13**, Once a state of this size is reached, the ```abstractionDistance``` for this state is set to 0.
 * ```stateSpacePostProcessing : BOOL_VALUE```, **default: true**, Specifies whether final heap states are collapsed in an advanced way, i.e. by checking if one covers another (w.r.t. their language).
 * ```collapseRules : BOOL_VALUE```, **default: true**, Specifies whether external nodes of rules are allowed to be  collapsed before applying abstraction.
