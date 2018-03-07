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
 * ```"enabled" : BOOLEAN_VALUE```, **default: false**

### Options
Properties that influence the state space generation, such as abstraction strategies or abort criteria, are settled here. 

```
    "options":{}
```
Filling this section is *completely optional*. 
All available options are listed [[here|options]].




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

