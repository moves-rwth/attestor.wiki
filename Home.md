# Contents

### Quickstart

* [[What is Attestor?|Home#what-is-attestor]]
* [[System Requirements|Home#system-requirements]]
* [[Reproducing Benchmarks|Home#reproducing-benchmarks]] (without installation)
* [[Installation|Home#installation]]
* [[Getting Started|Home#getting-started]]
* [[Troubleshooting|Troubleshooting]]

### Documentation

* [[Detailed Walkthrough|Walkthrough]]
* [[Command Line Options|Command-Line-Options]]
* [[LTL Specification Syntax|LTL-Specifications]]
* [[Graphical User Interface|Graphical-User-Interface]]
* [[Architecture|Architecture]]
* [[Glossary|Glossary]]

### People and Publications

* [[People|Home#people]]
* [[Publications|Home#publications]]

# What is Attestor?

Attestor is a verification tool that attempts to achieve both of these goals.
To this aim, it first constructs an abstract state space of the input program by means of symbolic execution. Each state depicts both links between heap objects and values of program variables using a graph representation. Abstraction is performed on state level by means of graph grammars. They specify the data structures maintained by the program, and describe how to summarise substructures of the heap in order to obtain a finite representation. After labelling each state with propositions that provide information about structural properties such as reachability or heap shapes, the actual verification task is performed in a second step. To this aim, the abstract state space is checked against a user-defined LTL specification.  In case of violations, a counterexample is provided.

# System Requirements

The following software has to be installed prior to the installation of Attestor:

- [Java JDK 1.8][3]
- [Apache Maven][4]
- (Windows) Since Attestor uses [soot][13], please make sure that rt.jar is in your CLASSPATH.

# Reproducing Benchmarks

     (Unix-based operating systems)
     $ git clone https://github.com/moves-rwth/attestor-examples.git
     $ chmod +x run.sh
     $ ./run.sh
     
     (All operating systems)
     $ git clone https://github.com/moves-rwth/attestor-examples.git
     $ mvn clean install exec:exec@run

Given the [[system requirements|Home#system-requirements]], no installation of Attestor is required to reproduce and comprehend previously reported benchmark results. We collect all benchmarks in a [separate repository](https://github.com/moves-rwth/attestor-examples) including auxiliary scripts to install, run and evaluate all benchmarks. Please confer the documentation in the [benchmark repository](https://github.com/moves-rwth/attestor-examples) for further details.

# Installation

    $ git clone https://github.com/moves-rwth/attestor.git
    $ mvn install

Please note that the installation requires an internet connection as maven will install additional dependencies.

# Getting Started

After installation, an executable jar file is created in the directory `target` within the cloned repository. The name of executable jar is of the form 

     attestor-<VERSION>-jar-with-dependencies.jar 

where `<VERSION>` is the previously cloned version of the Attestor repository.
To execute Attestor, it suffices to run

     $ java -jar attestor-<VERSION>-jar-with-dependencies.jar 

from within the `target` directory. 
This should display a help page explaining all available [[command line options|Glossary#Command-Line-Options]].
Since the above jar file contains all dependencies, it is safe to rename it and move the file to a more convenient directory.

Detailed step-by-step instructions on using Attestor to analyze Java programs are found on the [[detailed walkthrough page|Walkthrough]].

Furthermore, we maintain a collection of running examples (including source code, user-defined graph grammars, and configuration files) in a [separate repository](https://github.com/moves-rwth/attestor-examples). All of these examples can be directly executed using provided auxiliary scripts. Please confer the documentation in the examples repository for further details.

# People

Attestor is developed at the [Chair for Software Modeling and Verification](https://moves.rwth-aachen.de/) at [RWTH Aachen University](http://www.rwth-aachen.de/) by

* [Christoph Matheja](http://moves.rwth-aachen.de/people/cmatheja/),
* Hannah Arndt,
* [Christina Jansen](http://moves.rwth-aachen.de/people/cjansen/), and
* [Thomas Noll](https://moves.rwth-aachen.de/people/noll/).

# Publications 

- Christina Jansen, Jens Katelaan, Christoph Matheja, Thomas Noll, Florian Zuleger: [Unified Reasoning About Robustness Properties of Symbolic-Heap Separation Logic][6]. ESOP: 611-638 (2017)
- Jonathan Heinen, Christina Jansen, Joost-Pieter Katoen, Thomas Noll: [Juggrnaut: using graph grammars for abstracting unbounded heap structures][7]. Formal Methods in System Design 47(2): 159-203 (2015)
- Jonathan Heinen, Christina Jansen, Joost-Pieter Katoen, Thomas Noll: [Verifying pointer programs using graph grammars][8]. Sci. Comput. Program. 97: 157-162 (2015)
- Christoph Matheja, Christina Jansen, Thomas Noll: [Tree-Like Grammars and Separation Logic][9]. APLAS: 90-108 (2015)
- Christina Jansen, Thomas Noll: [Generating Abstract Graph-Based Procedure Summaries for Pointer Programs][10]. ICGT 2014: 49-64



[1]: https://moves-rwth.github.io/attestor/doc/
[2]: https://github.com/moves-rwth/attestor-examples/tree/stable
[3]: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
[4]: http://maven.apache.org/
[5]: https://arxiv.org/abs/1705.03754
[6]: https://link.springer.com/chapter/10.1007/978-3-662-54434-1_23
[7]: https://link.springer.com/article/10.1007/s10703-015-0236-1
[8]: http://www.sciencedirect.com/science/article/pii/S0167642313002967
[9]: https://link.springer.com/chapter/10.1007/978-3-319-26529-2_6
[10]: https://link.springer.com/chapter/10.1007/978-3-319-09108-2_4
[11]: https://en.wikipedia.org/wiki/Shape_analysis_(program_analysis)
[12]: https://en.wikipedia.org/wiki/Graph_rewriting
[13]: https://github.com/Sable/soot
[14]: https://github.com/moves-rwth/attestor-examples/tree/archetype
[15]: https://github.com/moves-rwth/attestor/wiki/Running-Attestor-from-the-command-line
[16]: https://github.com/moves-rwth/attestor/wiki/Settings-file
