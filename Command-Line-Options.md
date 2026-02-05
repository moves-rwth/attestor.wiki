This is a collection of all command line options within Attestor sorted by category.
* [[ General Options |Command-line-options#general-options]]
* [[ Input Options |Command-line-options#input-options]]
* [[ Options Guiding Abstraction and Concretisation|command-line-options#Options-guiding-abstraction-and-concretisation]]
* [[ Analysis Options |Command-line-options#analysis-options]]
* [[ Export Options |Command-line-options#export-options]]

## General Options

### `--description`, `-d` _TEXT_

Optionally provides a brief textual description of the specified analysis.  

### `--load`, `-l` _SETTINGS_FILE_
Additionally loads all command line options that are contained in the supplied [[settings file|Settings-file]].
A settings file may contain all command line options presented on this page except for `--load`.
In case of conflicting options, explicitly provided command line options have precedence over options in the settings file.

If `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]) is set then the common root path is added as a prefix to the classpath.

Notice that loaded files may not contain the `--load` option again.

### `--root-path`, `-rp` _PATH_

Determines the provided path as a common prefix for all other paths provided in command line options.
More precisely, affected options whose arguments are concatenated with prefix _PATH_ are: 
- `--load` ([[link|Command-Line-Options#--load--l-settings_file]])
- `--classpath` ([[link|Command-Line-Options#--classpath--cp-path_to_class_files]])
- `--grammar` ([[link|Command-Line-Options#--grammar--g-grammar_file]])
- `--inductive-predicates` ([[link|Command-Line-Options#--inductive-predicates--sid-sid_file]])
- `--initial` ([[link|Command-Line-Options#--initial--i-initial_heap_file]])
- `--initial-heap` ([[link|Command-Line-Options#--initial-heap--ih-symbolic_heap_file]])
- `--contract` ([[link|Command-Line-Options#--contract-contract_file]])
- `--export` ([[link|Command-Line-Options#--export--e-path]])
- `--export-grammar` ([[link|Command-Line-Options#--export-grammar-path]])
- `--export-large-states` ([[link|Command-Line-Options#--export-large-states-path]])
- `--export-contracts` ([[link|Command-Line-Options#--export-contracts-path]])
- `--save-contracts` ([[link|Command-Line-Options#--save-contracts-path]])

If option `--root-path` is not given, the root path is set to the empty string.

## Input Options

### `--class`, `-c` _CLASSNAME_

Determines the class containing the top-level method to be analysed. 
This method is set via `--method` ([[link|Command-Line-Options#--method--m]]) 

### `--classpath`, `-cp` _PATH_TO_CLASS_FILES_

Determines the path to the classes that should be analyzed. 
 
If `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]) is set then the common root path is added as a prefix to the class path.

### `--contract` _CONTRACT_FILE_

Loads a user-supplied [[contract|Glossary#contract]] from the provided file that can be directly applied if the corresponding method is encountered.

Please confer [[syntax for contract files|Contract-File-Syntax]] for further details on manually writing contract files.

If `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]) is set then the common root path is added as a prefix to the contract file.

### `--grammar`, `-g` _GRAMMAR_FILE_

Loads a user-supplied [[graph grammar|Glossary#hyperedge-replacement-grammar]] from the provided _GRAMMAR_FILE_.

Please confer [[syntax for graph grammars|Graph-Grammar-Syntax]] for further details on writing custom graph grammars.

If `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]) is set then the common root path is added as a prefix to the grammar file.

### `--inductive-predicates`, `-sid` _SID_FILE_

Loads a user-supplied [[system of inductive predicate definitions|Glossary#system-of-inductive-predicate-definitions]] (SID) written in a fragment of symbolic heap separation logic. The SID will internally be converted into a [[graph grammar|Glossary#hyperedge-replacement-grammar]]. Please confer the [[syntax for inductive predicate definitions|SID-Syntax]] for further details on writing custom predicate definitions.

If `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]) is set then the common root path is added as a prefix to the input file.


### `--initial`, `-i` _INITIAL_HEAP_FILE_

Determines the heap of the [[initial state|Glossary#initial-state]] as the [[heap configuration|Glossary#heap-configuration]] provided in _INITIAL_HEAP_FILE_. If no initial heap is provided, the analysis assumes an initially empty heap.

Please confer [[syntax for heap configurations|Heap-Configuration-Syntax]] for further details on manually specifying heap configurations.

If `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]) is set then the common root path is added as a prefix to the initial heap file.

### `--initial-heap`, `-ih`, _SYMBOLIC_HEAP_FILE_

Determines the heap of the [[initial state|Glossary#initial-state]] as the as the [[heap configuration|Glossary#heap-configuration]] corresponding to the unique model of the [[symbolic heap|Glossary#symbolic-heap]] provided in _SYMBOLIC_HEAP_FILE_. If no initial heap is provided, the analysis assumes an initially empty heap. 

Please confer the [[syntax for symbolic heaps|Symbolic-Heap-Syntax]] for further details on manually specifying initial states. 

If `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]) is set then the common root path is added as a prefix to the initial heap file.

### `--method`, `-m` _METHOD_NAME_

Sets the name of the top-level method in the class determined by `--class` ([[link|Command-Line-Options#--class--c-classname]]) that should be analyzed.

Notice that the method must be uniquely identifiable by its name without taking parameters into account. 

If the supplied method has parameters, it is recommended to also supply a suitable [[initial state|Glossary#initial-state]] via `--initial` ([[link|Command-Line-Options#--initial--i-initial_heap_file]]).

### `--predefined-grammar`, `-pg` _name_

Adds a predefined [[graph grammar|Glossary#hyperedge-replacement-grammar]] with the provided name to the grammars used in the analysis. The fixed [[node type|Glossary#type]] and [[selector|Glossary#selector]] names can be renamed using `--rename` ([[link|Command-Line-Options##--rename--r-oldclassnewclass-oldsel1newsel1-]]). 

Please confer the list of [[predefined data structures|Predefined-Data-Structures]] for further details on available predefined graph grammars.

### `--rename`, `-r` _oldClass=newClass_ _oldSel1=newSel1_ _..._

Renames the provided class, i.e. [[node type|Glossary#type]], together with the [[selectors|Glossary#selector]] of the specified class.

### `--abstraction-rule` _ABSTRACTION-RULE_FILE_

Determines file with the [[abstraction rules|Glossary#abstraction-rules]] for the predicate anaylsis checking for termination.

Please confer the [[syntax for abstraction rules|Abstraction-Rules-Syntax]] for further details on manually specifying initial states. 

If `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]) is set then the common root path is added as a prefix to the initial heap file.

## Options Guiding Abstraction and Concretisation

### `--admissible-abstraction`, `-a`
Discards certain [[abstractions|Glossary#abstraction]] to establish a weak version of [[admissibility|Glossary#admissible-heap-configuration]]: If a [[node|Glossary#node]], say _u_, has an [[attached variable|Glossary#attached-variable]] then _u_ may not belong to the nodes of an [[embedding|Glossary#embedding]] used for abstraction. The same holds for [[base markings|Glossary#base-marking]], which are treated like [[variables|Glossary#variable-edge]]. [[Constants|Glossary#constant]] and [[composed markings|Glossary#composed-marking]] are not considered unless the options `--admissible-constants` ([[link|Command-Line-Options#--admissible-constants--ac]]) and `--admissible-markings` ([[link|Command-Line-Options#--admissible-markings--am]]) are set, respectively.

### `--admissible-constants`

If `--admissible-abstraction` ([[link|Command-Line-Options#--admissible-abstraction--a]]) is set then this option treats [[constants|Glossary#constant]] the same as variables when checking whether an [[abstraction|Glossary#abstraction]] violates [[admissibility|Glossary#admissible-heap-configuration]].

Otherwise, this option has no effect.

### `--admissible-markings`
If `--admissible-abstraction` ([[link|Command-Line-Options#--admissible-abstraction--a]]) is set then this option treats [[composed markings|Glossary#composed-marking]] the same as variables when checking whether an [[abstraction|Glossary#abstraction]] violates [[admissibility|Glossary#admissible-heap-configuration]].

Otherwise, this option has no effect.

### `--admissible-full`
Enforces that all [[program states|Glossary#program-state]] are [[admissible|Glossary#admissible-heap-configuration]] before they are added to the [[state space|Glossary#state-space]]. This is achieved by performing additional [[materialisation|Glossary#materialisation]] steps.
 
Notice that this option does _not_ influence how [[abstraction|Glossary#abstraction]] is performed.

### `--no-chain-abstraction`

By default, [[program states|Glossary#program-state]] in a chain, i.e. a sequence of program states with exactly one predecessor and exactly one successor that do not require immediate [[abstraction|Glossary#abstraction]] (e.g. `return`, `procedure calls`, etc.) are not abstracted individually, but just inserted into the [[state space|Glossary#state-space]] as is. This is an optimization to avoid unnecessary expensive computations of abstractions.

If this option is enabled, however, all program states will be abstracted before they are added to the state space.  

### `--no-rule-collapsing`

By default, an [[embedding|Glossary#embedding]] computed during [[abstraction|Glossary#abstraction]] may map multiple [[external nodes|Glossary#external-node]] of a [[rule|Glossary#rule]] to the same node in a given [[heap configuration|Glossary#heap-configuration]]. 

This option enforces that external nodes always refer to different nodes.

### `--indexed`

If one or more of the supplied [[graph grammars|Glossary#hyperedge-replacement-grammar]] is [[indexed|Glossary#index]] then this option enables the use of this index for [[abstraction|Glossary#abstraction]] and [[materialisation|Glossary#materialisation]].

### `--post-processing`

If `--admissible-abstraction` ([[link|Command-Line-Options#--admissible-abstraction--a]]) is set then this 
option applies a more aggressive [[abstraction|Glossary#abstraction]] that may violate [[admissibility|Glossary#admissible-heap-configuration]] to all [[final states|Glossary#final-state]] encountered during [[state space generation|Glossary#state-space-generation]] in order to reduce the total number of final states.

Otherwise, this option has no effect.

### `--canonical`

Enforces that every [[program states|Glossary#program-state]] in generated [[state spaces|Glossary#state-space]] is a [[canonical state|Glossary#canonical-state]], i.e. its [[heap language|Glossary#heap-language]] is disjoint from the heap language of every other program state in the state space.

This option disables various optimizations and will thus typically result in a larger [[state space generation|Glossary#state-space-generation]] time.
Option `--canonical` has to be switched on, however, if detected [[counterexamples|Glossary#counterexample]] should be checked for [[spuriousity|Glossary#spurious-counterexample]].

If `--admissible-abstraction` ([[link|Command-Line-Options#--admissible-abstraction--a]]) is set then `--canonical` is a shortcut for
- `--admissible-full`,
- `--admissible-constants`,
- `--admissible-markings`, 
- `--no-chain-abstraction`, and
- it is incompatible with `--post-processing`.

Otherwise, option `--canonical` has the same effect as `--no-chain-abstraction` ([[link|Command-Line-Options#--no-chain-abstraction]]).

## Analysis Options

### `--model-checking`, `-mc` _LTL_FORMULA_

Adds a specification in [[linear temporal logic|Glossary#linear-temporal-logic]] that Attestor attempts to verify for the generated [[state space|Glossary#state-space]]. If the specification does not hold, a [[counterexample|Glossary#counterexample]] is provided.

Further details regarding the syntax of specifications and supported [[atomic propositions|Glossary#atomic-proposition]] are found in the [[LTL specifications|LTL-Specifications]].

Please note that the atomic propositions used within the supplied specification influences [[state space generation|Glossary#state-space-generation]] due to additional time required to compute labels and necessary [[grammar refinement|Glossary#grammar-refinement]].

### `--no-garbage-collector`, `-ngc`

Disables the counterpart to [Java's garbage collector](http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html) in the [[concrete semantics|Glossary#concrete-semantics]] and [[abstract semantics|Glossary#abstract-semantics]].

### `--max-state-space`, `-ms` _INTEGER_

Determines the maximal number of [[program states|Glossary#program-state]] to be encountered within a single [[state space generation|Glossary#state-space-generation]] until the analysis is aborted.

By default, the maximal number of program states is set to 5000.

### `--max-heap`, `-mh` _INTEGER_

Determines the maximal number of [[nodes|Glossary#node]] encountered within the [[heap configuration|Glossary#heap-configuration]] of any [[program state|Glossary#program-state]] until the analysis is aborted.

By default, the maximal number of nodes is set to 50.

### `--predicate`

Activates the [[predicate anaylsis|Glossary#predicate-analysis]] on the given program. Requires [[defining abstraction rules|Command-Line-Options#--abstraction-rule-abstraction-rule_file]] to be set or given by predefined abstraction rules.

By default the predicate analysis is disabled.

## Export Options

### `--export`, `-e` _PATH_

Exports a [[report|Glossary#report]] that allows to graphically explore the generated [[state space|Glossary#state-space]].

The exported report is written to a directory `ROOT_PATH/PATH`, where `ROOT_PATH` is the path determined by `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]).

### `--export-contracts` _PATH_

Exports all generated [[contracts|Glossary#contract]] for graphical inspection.

The exported contracts are written to a directory `ROOT_PATH/PATH`, where `ROOT_PATH` is the path determined by `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]).

If the generated contracts should be reused for another analysis, i.e. they should be supplied using `--contract` ([[link|Command-Line-Options#--contract-contract_file]]), use the option `--save-contracts` ([[link|Command-Line-Options#--save-contracts-path]]) instead. 


### `--export-grammar` _PATH_

Exports the [[graph grammars|Glossary#hyperedge-replacement-grammar]] used within the analysis.

The exported grammar is written to a directory `ROOT_PATH/PATH`, where `ROOT_PATH` is the path determined by `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]).

### `--export-large-states` _PATH_

Exports only the [[program states|Glossary#program-state]] that exceed the threshold determined by `--max-heap` ([[link|Command-Line-Options#--max-heap--mh-integer]]).

The exported states is written to a directory `ROOT_PATH/PATH`, where `ROOT_PATH` is the path determined by `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]).

### `--save-contracts` _PATH_

Stores all generated [[contracts|Glossary#contract]] in a format that can be imported again using option `--contract` ([[link|Command-Line-Options#--contract-contract_file]]).

The contracts are stored in a directory `ROOT_PATH/PATH`, where `ROOT_PATH` is the path determined by `--root-path` ([[link|Command-Line-Options#--root-path--rp-path]]).

To visualize generated contracts, use option `--export-contracts` ([[link|Command-Line-Options#--export-contracts-path]]) instead.

## Logging Options

Logging options determine how many details are reported by Attestor during the analysis.
All logging options are mutually exclusive.

### `--quiet`, `-q`

Suppresses all output generated by the logger.

### `--verbose`, `-v`

Generate additional logging output that does not require knowledge about implementation details.

### `--debug`

Generate additional logging output that may require deep knowledge about implementation details.