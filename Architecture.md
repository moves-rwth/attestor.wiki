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

![State space generation loop](https://raw.githubusercontent.com/moves-rwth/attestor/site/states-space-generation.png)

#### Model Checking

#### Counterexample Generation

#### Output 

#### Attestor API

#### Frontend