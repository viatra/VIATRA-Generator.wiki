Welcome to the VIATRA Solver, an efficient graph solver for generating well-formed models!

# About

VIATRA Solver is a framework for automatically generating well-formed instance models for domain-specific languages. 
- The framework natively supports instance generation for EMF metamodels, optionally, by extending an existing model. The generated models are presented as standard instances of the target domain.
- the solver creates models that satisfy well-formedness constraints of the target language, which is given as an input to the framework. Currently, well-formedness constraints can be specified in the VQL graph query language of the VIATRA query and transformation framework, but the solver framework is designed in a way to incorporate OCL constraints in the future. 
- The framework translates the language specification to a logic problem, which is solved by an underlying first order logic solver to create valid graph models. Currently, our solution supports Alloy (with back-end SAT solvers like Sat4j and Minisat), Z3 SMT solver, and features a new graph solver. The framework use the background solvers automatically, so no additional skill is required by the language developers.
- The framework supports the visualisation of output graph models and collects the runtime statistics of the solvers.
- The framework features an editor to select the target domain and to configure the generation process. 


## [User Guide](https://github.com/viatra/VIATRA-Generator/wiki/UserGuide)

## [Developer Guide](https://github.com/viatra/VIATRA-Generator/wiki/DeveloperGuide)

# Publications

## Talks:
* [**Modeling Languages**](https://modeling-languages.com): [A Graph Solver for Automatically Generating Consistent Models](https://modeling-languages.com/a-graph-solver-for-automatically-generating-consistent/)
* **Hungarian Academy of Sciences**: [Innovation of Hungarian researchers could revolutionise car-industry design technology testing](http://mta.hu/english/innovation-of-hungarian-researchers-could-revolutionise-car-industry-design-technology-testing-108434)

## Selected Papers:
* Varró, D., Semeráth, O., Szárnyas, G., and Horváth, Á., "Towards the Automated Generation of Consistent, Diverse, Scalable and Realistic Graph Models", Graph Transformation, Specifications, and Nets, 2018.
* Semeráth, O., Nagy, A S., and Varró, D., "A Graph Solver for the Automated Generation of Consistent Domain-Specific Models", 40th International Conference on Software Engineering (ICSE 2018).
* Semeráth, O., and Varró, D., "Iterative Generation of Diverse Models for Testing Specifications of DSL Tools", 21st International Conference on Fundamental Approaches to Software Engineering (FASE 2018).
* Semeráth, O., and Varró, D., "Graph Constraint Evaluation over Partial Models by Constraint Rewriting", 10th International Conference on Theory and Practice of Model Transformation (ICMT 2017).
* Semeráth, O., Barta, Á., Szatmári, Z., Horváth, Á., and Varró, D., "Formal Validation of Domain-Specific Languages with Derived Features and Well-Formedness Constraints", International Journal on Software and Systems Modeling (SOSYM 2017)
* Semeráth, O., Debreceni, C., Horváth, Á., and Varró, D., "Incremental Backward Change Propagation of View Models by Logic Solvers", 19th International Conference on Model Driven Engineering Languages and Systems (MODELS 2016)
* Semeráth, O., Vörös, A., and Varró, D., "Iterative and Incremental Model Generation by Logic Solvers", 19th International Conference on Fundamental Approaches to Software Engineering (FASE 2016)
* Semeráth, O., Horváth, Á., and Varró, D., "Validation of Derived Features and Well-Formedness Constraints in DSLs by mapping graph queries to an SMT-solver", International Conference on Model Driven Engineering Languages and Systems (MODELS 2013)
