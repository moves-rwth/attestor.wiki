Abstracion rules are specified  as a JSON-array of rules having the following form:
```json
[{
  "nonterminal": String,
  "forward":[[formula, ...], ...],
  "backward":[formula, ...],
}, ...
]
```

 * `nonterminal`: the [[ nonterminal | glossary#nonterminal ]] on the left hand side of this rule
 * `forward`: a list of a list of formulae for rule and every every non-terminal edge, where the formula describes the transformation of the index from the left hand side to the right hand side. You may use "$INDEX" to refer to the index of the left hand side, integer constants and plus and minus.
 * `backward`: a list of formulae for every rule, where the formula describes the transformation of the index from the right hand side to the left hand side. You may use "$ASSIGN[i]" to refer to the index of the ith index on the right hand side, integer constants and plus and minus.

***

 * [Here](https://github.com/moves-rwth/attestor/blob/master/SLList/SLList-abstraction.json) you can see
an example of abstraction rules modelling singly linked lists.