The settings file contains all information attestor needs for analysing or verifying a Java program. It is provided in JSON-format and contains four main sections: input, output, options and modelChecking.

A skeleton settings file can be found [here](https://github.com/moves-rwth/attestor-examples/blob/master/settings_skeleton.json).

Note on paths: We recommend using relative paths and the command line option ```"rp" <ROOT_PATH>``` if the root location of those paths differs from the home directory of attestor.

### Input
This section is dedicated to the input for the state space generation. That is, the program-to-be-analysed, the HRG(s) and the initial heap state is expected. The input skeleton looks like the following

```
"input":{
        "program":{
            "classpath":"PATH_TO_YOUR_CLASS",
            "class":"CLASSNAME",
            "method":"NAME_OF_METHOD_TO_BE_ANALYSED"
        },
        "initialState":{},
        "predefinedGrammars":[],
        "userDefinedGrammar":{}
    }
```
This setting corresponds to a program analysis on an empty heap **without any abstraction** (as no grammar for abstraction and no initial state are provided)! You may change this by providing

* an initial heap
  ```
  "initialState":{
      "path":"PATH_TO_YOUR_INITIAL_STATE",
       "file":"NAME_OF_YOUR_INITIAL_STATE.json"
  }
  ```
* a direction to use arbitrary many predefined grammars 
  ```
  "predefinedGrammars":[
        { "type": "BT", "definition":"YOUR_DS_RENAMING_FILE_HERE" },
        { "type": "DLList", "definition":"YOUR_SECOND_DS_RENAMING_FILE_HERE" }
  ]
  ```
  The following predefined grammars are available:
  1. SLList, standard singly-linked list, where each element of type `ListNode` contains `next`-field
  2. DLList, standard doubly-linked list, where each element of type `DLListNode` contains a `next`- and `prev`-field
  3. BT, standard binary tree, where each element of type `BTNode` contains a `left`- and `right`-field

 In case the user-provided data structure has different names for the type or fields, please specify this in a seperated  renaming file. A skeleton renaming file for each predefined data structure is provided in [`/assets/dataStructures`](https://github.com/moves-rwth/attestor/tree/master/src/main/assets/dataStructures). Please modify this file according to your needs.

* a user-defined grammar
  ```
  "userDefinedGrammar":{
      "path":"PATH_TO_YOUR_GRAMMAR_FILE",
      "file":"YOUR_GRAMMAR_FILE.json"
  }
  ```

  For an example grammar file see [singly-linked list grammar](https://github.com/moves-rwth/attestor/blob/master/src/main/assets/predefinedGrammars/SLList.json).

* user-defined contracts 
  ```
        "contracts":{
            "path":"PATH_TO_YOUR_CONTRACT_FILES",
            "files":["FILENAME_1","FILENAME_2"],
        },
  ```
Whenever the analysis finds a precondition which is specified in the contracts, it will apply the given postconditions instead of analysing the method. You can combine this with the output option "contracts" to analyse expensive methods only once.

Note that you may specify a default path by 
```"defaultPath":"YOUR_DEFAULT_PATH"```
that relieves you from providing a classpath and path for the initial state and grammar. The default path is overridden by any specific path you define.

### Output
In this section the output behaviour of attestor is set. Its skeleton is the following

```
    "output":{}
```

Filling this section is *completely optional*. If it is left empty, no output (except from a textual analysis summary) will be generated.
Possible options are:

* statespace, to generate a html file of the generated state space and of all states in it, so that you can explore it.  
 ```"stateSpace":{"path":"PATH_TO_STATESPACE_FOLDER", "folder":"NAME_OF_STATESPACE_FOLDER"}```
* grammar, to generate a html file containing the grammar (Use this to check whether the grammar looks as you expected).    
```"grammar":{"path":"PATH_TO_FOLDER","folder":"FOLDER_FOR_GRAMMAR"}```
* contracts, to generate json files containing (some) generated contracts for reuse
```
      "contracts":{
            "path":"PATH_TO_FOLDER",
            "requestedContracts":[
            {
                "signature":"SIGNATURE_OF_REQUESTED_METHOD",
                "filename":"FILE_TO_STORE_THE_CONTRACT"
            }
            ]
        }
```
* report, to generate a output that can be read by the report application.    
```"report":{"path":"PATH_TO_FOLDER"}```

Note that you may specify a default path by 
```"defaultPath":"YOUR_DEFAULT_PATH"```
that relieves you from providing  each path separately. The default path is overridden by any specific path you define.  

You can also use the predefined folder names instead of specifying them yourself.


***
**For debugging purpose only**

* customHCs, to generate an html file containing debug HCs    
```"customHCs":{"path":"PATH_TO_FOLDER","folder":"FOLDER_FOR_HCS"}```

The list of debug HCs is tracked in the output settings and filled with output settings' method:
```addCustomHc(String label, HeapConfiguration hc)```


### Options
Properties that influence the state space generation, such as abstraction strategies or abort criteria, are settled here. 

```
    "options":{}
```
Filling this section is *completely optional*. Possible options are:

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
 * ```"aggressiveReturnAbstraction" : BOOL_VALUE```, **default: true**
 If this option is enabled, abstraction ignores the ```minDereferenceDepth``` at return statements. Note: This may reduce the number of terminal states of a method and thereby shrink the overall state space considerately!
 * ```"removeDeadVariables" : BOOL_VALUE```, **default: true**
 If this option is enabled, dead variables are automatically removed from the heap.
 * ```"indexedMode" : BOOL_VALUE```, **default: false**
 If this option in enabled, analysis will additionally consider the index of nonterminals. Note that running attestor in the indexed mode can handle both indexed and non-indexed nonterminals, but causes some overhead. For an example of a case study running in indexed mode see the [AVL tree case study](https://github.com/moves-rwth/attestor-examples/tree/master/avltree).
 * ```aggressiveAbstractionThreshold : INT_VALUE```, **default: 13**, Once a state of this size is reached, the ```abstractionDistance``` for this state is set to 0.
 * ```stateSpacePostProcessing : BOOL_VALUE```, **default: true**, Specifies whether final heap states are collapsed in an advanced way, i.e. by checking if one covers another (w.r.t. their language).



### Model Checking
In this section the LTL formula, that need checking, are provided. If this section is left empty, no model checking is performed. Instead only a state space is generated (this includes simple checks for null pointer derefs! TODO: more?).

```
    "modelChecking":{}
```
Filling this section is *completely optional*. Possible options are:

 * ```"enabled" : BOOL_VALUE```, **default: false**
 Turns model checking on/off.

 * ```"formulae" : FORMULA_STRING```, **default: ""**
 A semicolon-separated string of [[LTL formulae in positive normal form|ltl-formula ]].

