Graph grammars are specified as a JSON-array of rules having the following form:
```json
{
  "nonterminal": String,
  "rank":Number,
  "reductionTentacles":[Boolean],
  "index":[String],
  "rules":[ HeapConfigurationObject ]
}
```

 * `nonterminal`: the [[ nonterminal | glossary#nonterminal ]] on the left hand side of this rule
 * `rank` see [[ rank | glossary#rank ]]
 * `reductionTentacles` is `true` at position i if the i'th tentacle is a [[reduction tentacle | glossary#reduction-tentacle ]]
 * `index` is an optional attribute for indexed grammars. (For its syntax see [[here|index-syntax]].)
 * `rules` is an array of heap configurations which form the right hand sides of this rule. 
(For their syntax see [[here | heap-configuration-syntax ]].)

***

 * [Here](https://github.com/moves-rwth/attestor-examples/blob/master/SLList/configuration/grammar/SLList.json) you can see
an example of a grammar without indices modelling singly linked lists.
 * [Here](https://github.com/moves-rwth/attestor-examples/blob/master/AVLTree/configuration/grammar/avltree.json) you can
see an example of an indexed grammar modelling AVL trees.