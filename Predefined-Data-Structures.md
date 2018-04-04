This page lists and briefly explains all built-in [[graph grammars|Glossary#hyperedge-replacement-grammar]] of Attestor. These grammars can be used without providing a grammar file (see [[command line options|Command-Line-Options#--predefined-grammar--pg-name]]). Every predefined grammar makes certain assumptions about the the underlying classes, e.g. the names of [[selectors|Glossary#selector]]. These assumptions can be modified using the [[renaming option|Command-Line-Options#--rename--r-oldclassnewclass-oldsel1newsel1-]].

Furthermore, notice that a collection of customized graph grammars is found in the [examples repository](https://github.com/moves-rwth/attestor-examples).

# Structure 
For each predefined grammar, we collect the *name* of the grammar, which is used to tell Attestor to use the grammar's rules for [[abstraction|Glossary#abstraction]].
Moreover, we provide a grammar file that can be modified to create a customized grammar.
We also describe a class definition of the underlying data structure and key figures about [[types|Glossary#type]], [[selectors|Glossary#selector]], [[nonterminals|Glossary#nonterminal]], and [[external nodes|Glossary#external-node]] belonging to the grammar.

# Singly-linked list segments
###### Name of the grammar: 
    
    RefSLL

A complete grammar file is found [here](https://github.com/moves-rwth/attestor/blob/master/src/main/assets/predefinedGrammars/SLList.json).

###### Java class

     class ListNode {
          public ListNode next;
     }

###### Key data

* Node types: 1
    - `ListNode`
* Selectors: 1 
    - `next`: pointer to successor of a list element
* Nonterminals: 1
    - `RefSLList`
* External nodes: 2
    - 0: head of the list segment
    - 1: tail of the list segment

# Doubly-linked list segments

###### Name of the grammar: 
    
    RefDLL

A complete grammar file is found [here](https://github.com/moves-rwth/attestor/blob/master/src/main/assets/predefinedGrammars/DLList.json).

###### Java class

     class DLListNode {
          public DLListNode next;
          public DLListNode prev;
     }

###### Key data

* Node types: 1
    - `DLListNode`
* Selectors: 2 
    - `next`: pointer to successor of a list element
    - `prev`: pointer to predecessor of a list element
* Nonterminals: 1
    - `RefDLList`
* External nodes: 4
    - 0: predecessor of the head of the list segment
    - 1: head of the list segment
    - 2: tail of the list segment
    - 3: successor of the tail of the list segment


# Binary Trees

###### Name of the grammar: 
    
    RefBT

A complete grammar file is found [here](https://github.com/moves-rwth/attestor/blob/master/src/main/assets/predefinedGrammars/BT.json).

###### Java class

     class BTNode {
          public BTNode left;
          public BTNode right;
     }

###### Key data

* Node types: 2
    - `NULL`: null location
    - `BTNode`: element of the binary tree
* Selectors: 2
    - `left`: pointer to left child of a node in the tree
    - `right`: pointer to right child of a node in the tree
* Nonterminals: 2
    - `RefBT`: Binary tree
    - `RefTP`: Binary tree segment  
* External nodes: 2
    - 0: null location
    - 1: root of the tree