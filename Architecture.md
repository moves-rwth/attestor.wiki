# Overview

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
* Parse Java jrogram 
* Parse [[grammar|Glossary#hyperedge-replacement-grammar]]
* Parse [[initial states|Glossary#initial-state]]
* Parse [[contracts|Glossary#contract]]


#### Marking Generation

#### Grammar & Abstraction Preprocessing

#### State Space Generation

#### Model Checking

#### Counterexample Generation

#### Output 