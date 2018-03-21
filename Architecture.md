Attestor is organized in _phases_ which are executed one after the other; each phase taking as an input the output of previous phases.
The following picture illustrates the main components of Attestor in which several phases are grouped into one.

![Overview of Attestor's architecture](https://raw.githubusercontent.com/moves-rwth/attestor/site/architecture.png)

#### Input
Apart from a Java program, a user has to provide a [[graph grammar|Glossary#hyperedge-replacement-grammar]] to guide the generation of an abstract [[state space|Glossary#state-space]].
Furthermore, it is possible to supply a specification in [[linear temporal logic|Glossary#linear-temporal-logic]] which is verified after state space generation.
In addition to that, one may supply [[contracts|Glossary#contract]] for program methods or library functions that should not be analyzed.
Please confer the page on [[command line options|Command-Line-Options]] for detailed explanations of the individual options to configure an analysis.

All of these inputs are parsed in their own phase. 
Hence, phase `Parsing Inputs` actually consists of the following phases:

* Command line interface
* Parse Java program 
* Parse [[grammar|Glossary#hyperedge-replacement-grammar]]
* Parse [[initial states|Glossary#initial-state]]
* Parse [[contracts|Glossary#contract]]

#### Marking Generation

Some [[LTL specifications|Glossary#linear-temporal-logic]] require that [[nodes|Glossary#node]] in a [[program state|Glossary#program-state]] are tracked along sequences of states. 

For example, to prove that every node is eventually visited by a [[variable|Glossary#variable-edge]] `x`, we fix an arbitrary node in an [[initial state|Glossary#initial-state]] and track it along all sequences leading to termination. Whenever variable `x` equals that  tracked node in a state, a corresponding [[atomic proposition|Glossary#atomic-proposition]] `{visited(x)}` is assigned to that state.

Notice that we have to fix an _arbitrary_ node in the above example. 
In other words, we have to consider all variants of the initial states in which different nodes have been fixed.
Nodes are fixed by a [[marking|Glossary#marking]], i.e. a special variable that is never accessed by the program and that is attached to the node that should be fixed. The marking generation phase is responsible for computing the set of all initial states with different markings. 
Actual markings are determined by the atomic propositions occurring in supplied LTL specifications.
 

#### Grammar & Abstraction Preprocessing

Depending on the [[atomic propositions|Glossary#atomic-proposition]] which occur in supplied [[LTL specifications|Glossary#linear-temporal-logic]], we first perform [[grammar refinement|Glossary#grammar-refinement]].
After that, the abstraction preprocessing phase computes the actual transformers used in the [[state space generation algorithm|Glossary#state-space-generation]], i.e. [[canonicalization|Glossary#canonicalization]],
 [[materialization|Glossary#materialization]], garbage collection, assignment of atomic propositions, etc.

#### State Space Generation

The figure below illustrates a high-level perspective of the [[state space generation|Glossary#state-space-generation]] loop (without procedure calls). 
The state space generation loop attempts to discover new [[program states|Glossary#program-state]] until a fixed point is reached. To this end, the [[abstract program semantics|Glossary#abstract-semantics]] is applied, i.e. states are [[concretized|Glossary#materialization]] such that the [[concrete semantics|Glossary#concrete-semantics]] can be executed. After that, during rectification, program states are cleaned up. For example, the garbage collector is executed. The resulting states are then [[abstracted|Glossary#canonicalization]], labeled with [[atomic propositions|Glossary#atomic-proposition]], and inserted into the state space if they are not [[subsumed|Glossary#Glossary#language-inclusion]] by already existing states. 

![State space generation loop](https://raw.githubusercontent.com/moves-rwth/attestor/site/states-space-generation.png)



#### Model Checking

The model checking phase attempts to verify every supplied [[LTL specification|Glossary#linear-temporal-logic]] for the previously generated [[state space|Glossary#state-space]].
For each specification, there are three possible outcomes:

* The specification is satisfied.
* The specification is violated. 
* The [[state space generation|Glossary#state-space-generation]] was prematurely aborted, e.g. by exceeding a threshold. In this case, it is unknown whether a specification holds. 

#### Counterexample Generation

If a previously checked [[LTL specification|Glossary#linear-temporal-logic]] is violated, a (potentially [[spurious|Glossary#spurious-counterexample]]) [[counterexample|Glossary#counterexample]] is generated.
Furthermore, it is possibly to verify that a counterexample is **not** spurious and obtain a concrete input triggering a violation of the specification in question.

#### Output 

The output of Attestor consists of 

1. the abstract [[state space|Glossary#state-space]] obtained during [[state space generation|Glossary#state-space-generation]],
2. [[contracts|Glossary#contract]] generated for all methods encountered during state space generation,
3. the model checking results for all supplied [[LTL specification|Glossary#linear-temporal-logic]], i.e. satisfied, violated and a [[counterexample|Glossary#counterexample]], or unknown.

#### API & Frontend

The Attestor API gives access to the [[state space|Glossary#state-space]], generated [[contracts|Glossary#contract], [[model checking|Glossary#model-checking]] results, [[counterexamples|Glossary#counterexample]], execution times for all phases, and the sizes of generated state spaces.

The Attestor frontend allows graphical exploration of state spaces, counterexamples, contracts, and supplied [[grammars|Glossary#hyperedge-replacement-grammars]].