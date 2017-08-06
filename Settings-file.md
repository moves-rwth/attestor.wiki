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
        "grammar":{}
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
  "grammar":{
      "path":"PATH_TO_YOUR_GRAMMAR_FILE",
      "file":"YOUR_GRAMMAR_FILE.json"
  }
  ```

  For an example grammar file see [singly-linked list grammar](https://github.com/moves-rwth/attestor/blob/master/src/main/assets/predefinedGrammars/SLList.json).

Note that you may specify a default path by 
```"defaultPath":"YOUR_DEFAULT_PATH"```
that relieves you from providing a classpath and path for the initial state and grammar. The default path is overridden by any specific path you define.

### Output
In this section the output behaviour of attestor is set. Its skeleton is the following

```
    "output":{}
```

Filling this section is *completely optional*. If it is left empty, no output will be generated.
Possible options are:

* statespace, to generate a html file of the generated state space and of all states in it, so that you can explore it.  
 ```"stateSpace":{"path":"PATH_TO_STATESPACE_FOLDER", "folder":"NAME_OF_STATESPACE_FOLDER"}```
* terminal states, to generate html files of each generated terminal state (this is especially useful if your statespace is quite large).  
 ```"terminalStates":{"path":"PATH_TO_FOLDER", "folder":"FOLDER_FOR_TERMINAL_STATES"}```
* grammar, to generate a html file containing the grammar (Use this to check whether the grammar looks as you expected).    
```"grammar":{"path":"PATH_TO_FOLDER","folder":"FOLDER_FOR_GRAMMAR"}```
* big states: use this to generate a html of each state exceeding a given threshold (Use this if you are unsure whether abstraction works as intended).  
```"bigStates":{"threshold":"THRESHOLD","path":"PATH_TO_FOLDER","folder":"FOLDER_FOR_BIG_STATES"}```

Note that you may specify a default path by 
```"defaultPath":"YOUR_DEFAULT_PATH"```
that relieves you from providing  each path separately. The default path is overridden by any specific path you define.  

You can also use the predefined folder names instead of specifying them yourself.

### Options
Properties that influence the state space generation, such as abstraction strategies or abort criteria, are settled here. Filling this section is *completely optional*. 
```
    "options":{}
```
If it is left empty, the following default is assumed:  

* maxStateSpaceSize = 3000   
 the analysis will terminate after the number of generated states exceeds this value
* maxStateSize = 50  
  the analysis will terminate after the size of one generated state exceeds this value 
* minDereferenceDepth = 0  
 if this value is >0, abstraction will be performed in a different mode, where embeddings may not use nodes reachable in 'value' steps from a variable.
* nullDistanceEnabled = false
 if this option is enabled, embeddings may not use nodes reachable in 'minDereferenceDepth' steps from ```null```
* aggressiveReturnAbstraction = true
 if this option is enabled, abstraction will ignore the minDereferenceDepth at return statements (this can reduce the number of terminal states of a method and can thereby shrink the overall statespace considerately).
* removeDeadVariables = true
if this option is enabled, a live variable analysis is performed and any dead variables are removed from the heap.
* indexedMode = false
if this option in enabled, analysis will consider the index of nonterminals 
* stateLabelingAutomaton = null
* stateRefinementAutomaton = null

You can set any of these options using ```"OPTION":"YOUR_VALUE"```

### Model Checking
In this section the LTL formula, that need checking, are provided. If this section is left empty, no model checking is performed. Instead only a state space is generated (this includes simple checks for null pointer derefs! TODO: more?).

```
    "modelChecking":{}
```