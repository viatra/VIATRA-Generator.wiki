# VIATRA Solver: User Guide

## Outline

This page provides a short user guide for using VIATRA Solver. The framework offers three methods to configure and execute model generation tasks: 
- **Eclipse plug-in:** In this mode the framework can be operated directly from the target modeling environment by installing it as an additional Eclipse plug-in. The model generator is configured with a high level configuration script file, which can be edited in a rich textual editor with content assist and validation. All metamodels and validation rules available in the editor can also be used to configure the model generator. The generation is initiated via the user interface. Recommended for prototyping the configuration file and supporting the language development.
- **Standalone Java application:** The framework runs as a standalone java application without the eclipse platform, so it can be run from command line. The framework is configured by the same configuration file, but there is no editor support in this mode. The metamodels and validation rules are referred as files. Recommended for using the generator in a toolchain.
- **Solver API:** And finally, _translation, solver_ and _visualization_ components can be configured and combined to build your custom generation process. Recommended for creating a custom generation process for a selected domain, or for calling graph generation in an algorithm.

## Configuration File
This section describes the syntax and semantics of VIATRA Solver configuration (```.vsconfig```) files.

### Goals and Scenarios
With the configuration file the developer is able to:
- Select the relevant classes and features for analysis (so called effective metamodel) by referring to original, unmodified modeling artefacts (e.g. ```.ecore``` files)
- Define all parameters of a model generation task (metamodels, well-formedness constraints and partial models)
- Configure the logic mapping and the underlying solver techniques
- Provide a lightweight platform for common model generation scenarios

Model generation scenarions include:
- the generation consistent set of model for a given domain (metamodel + constraints)
- Model extension and completion: obtain a consistent model from an initial seed
- Multi-step, iterative and incremental generation: start with small models of small (effective) metamodels, and gradually extend models with new types of elements

The integration of the following features into the configuration is under developement:
- Measure distance or coverage for an existing set of models (e.g. metamodel coverage)
- Ensure diversity of generated models (e.g. for equivalence partitioning or exclude previous solutions)
- Consistency, advanced consistency, subsumability, completeness and ambiguity checks

### Structure of configuration files

#### Basic Structure
A  ```ConfigurationScript``` in a ```.vsconfig``` file follows the consists of an import section (```Import```), then declares one or more variables (```Declaration```), and specifies one or more commands (```Command```):

```java
<ConfigurationScript>:= <Import>* (<Declaration> | <Command>)*
```

#### Import section

The import section refers to existing modeling artefacts to be included to the analysis. Currently ECore EPackages (```.ecore```) and VIATRA Query (```.vql```) files can be referred:

```java
<Import>:= <EPackageImport> | <ViatraImport>;
<EPackageImport>:= "import" "epackage" <STRING>;
<ViatraImport>:= "import" "viatra" <STRING>;
```
Files an be imported in two ways: by their _simbolic name_ (available in **Eclipse plug-in** mode, the referred files needs to be in the classpath), or by a _path_ (**Eclipse plug-in** and **Standalone Java application**).
For _simbolic names_, an EPackages are referred by its NS URI (```nsURI``` attribute), and Pattern Models by their package name (constructed by their package name and ```"Patterns"```). For example:

```c
import epackage	"http://www.inf.mit.bme.hu/viatrasolver/example/fam"
import viatra	"hu.bme.mit.inf.dslreasoner.domains.transima.fam.FamPatterns"
```

> Use content assist to list files on the classpath.

Additionally, files can be referred by their _path_:
```c
import epackage	"/inputs/FamMetamodel.ecore"
import viatra	"/inputs/FamPatterns.vql"
```

> In this case, content assist cannot help.

#### Declarations

The configuration file identifies elements by names. Valid identifiers are specified as follows:
```java
<ID>:= '^'?('a'..'z'|'A'..'Z'|'_') ('a'..'z'|'A'..'Z'|'_'|'0'..'9')*
<QualifiedID>:= <ID> ('.' <ID>)*
```

The configuration language supports the declaration of macros for an identifier. Currently the following declaration types are supported:
```java
<Declaration>:= <FileDeclaration>
	      | <MetamodelDeclaration>
	      | <PartialModelDeclaration>
	      | <GraphPatternDeclaration>
	      | <ConfigDeclaration>
	      | <ScopeDeclaration>
```

In general, a declaration introduces a variable with a name (```ID```) for a value, which can be refer instead of writing the value multiple times:
```java
<Declaration>:= "type" <ID> "=" <Value>
<Use>:= <ID> | <Value>
```

For example, the following declaration introduces a file variable ```LogFile```:
```java
file LogFile = "/outputs/log.txt"
```
From now on, file ```"/outputs/log.txt"``` can be referred from any part of the document as ```LogFile```.

#### Metamodels

Relevant elements from _EPackages_ can be collected to a _metamodel specification_, which can be used to configure the generator. A metamodel element is referred as follows:
```java
<MetamodelElement>:= (<QualifiedID> "::")? <ID> ('.' <ID>)?
```
The first (optional) qualified identifier selects the target _EPackage_ by its name. The other one or two identifier select the target metamodel element.

* _EClass_: First ```ID``` is the name of the _EClass_, second ```ID``` is empty.
* _EReference_: First ```ID``` is the name of the container _EClass_, second ```ID``` is the name of the _EReference_.
* _EAttribute_: First ```ID``` is the name of the container _EClass_, second ```ID``` is the name of the _EAttribute_.
* _EEnum_: First ```ID``` is the name of the _EEnum_, second ```ID``` is empty.
* _EEnumLiteral_: First ```ID``` is the name of the _EEnum_, second ```ID``` is the name of the _EEnumLiteral_.

The selected _EPackage_ needs to be in one of the imported packages. If the _EPackage_ is specified, then the first ```ID``` must be the name of a classifier from the package, otherwise the first ```ID``` needs to be a classifier in any of the imported packages. The second ```ID``` needs to be a name of an _EReference_, _EAttribute_, _EEnumLiteral_ in the classifier specified by the first ```ID```

Alternatively, one can refer to all of the elements in an _EPackage_:
```java
<AllPackageElement>:= "package" <QualifiedID> ("excluding" '{' <MetamodelElement> (',' <MetamodelElement>)*'}')?;
```
With the ```excluding``` keyword, a list of metamodel elements can be excluded from a package element. Only elements that are in the _EPackage_ can be excluded referred in the ```excluding``` section.

Finally, a metamodel specification consists of a list of ```MetamodelEntry```:
```java
<MetamodelSpecification>: '{' (<MetamodelEntry>) (',' <MetamodelEntry>)* '}';
<MetamodelEntry>: <MetamodelElement> | <AllPackageElement>;
```

An example metamodel specification is illustrated below:

```c
import epackage	"http://www.inf.mit.bme.hu/viatrasolver/example/fam"
metamodel SimpleFAM { FunctionalElement, Function, Function.subElements }
```

In summary, a metamodel specification select a list of elements from the imported packages.
* Each element have to be selected at most once
* If an _EClass_ is selected, then all supertype _EClasses_ also have to be selected.
* If an _EReference_ is selected, the source and target _EClasses_ also have to be selected.
* If an _EAttribute_ is selected, then the source _EClass_ also have to be selected.
* If an _EEnum_ type _EAttribute_ is selected, then the type also have to be selected.
* Only _EBoolean_, _EInt_, _EString_, _EDouble_, and _EEnum_ attributes are supported.
* If a, _EEnumLiteral_ is selected, then the containing _EEnum_ also have to be selected.

#### Constraints

The list of relevant patterns also need can be selected.
A single graph pattern is referred in the following way:
```java
<PatternElement>:= (<QualifiedID>'::')? <ID>;
```
The first optional ```QualifiedID``` refers to an imported VIATRA package, and ```ID``` is the name of a pattern in the selected package. If no package is specified, ```ID``` refers to a pattern available in any of the imported VIATRA packages..
All patterns can be selected from a package, optionally by excluding some unwanted patterns with the following construct:
```java
<AllPatternElement>: 'package' <QualifiedID> ('excluding' '{' <PatternElement> (',' <PatternElement>)* '}')?
```

A constraint specification consists of a list of pattern and package references:
```java
<PatternSpecification>:= '{' <PatternEntry> (',' <PatternEntry>)* '}';
<PatternEntry>:= <PatternElement> | <AllPatternElement>;
```

The analysis translates all patterns specified in a ```PatternSpecification```. If there are patterns that are not included into the specification, but referred by patterns that are (via ```find``` keyword), they are automatically included to the analysis.
Patterns annoted with ```@Constraint``` interpreted as well-formedness constraints, and patterns with ```@QueryBasedFeature``` act as the definition for _EAttributes_ and _EReferences_ marked as '''defived'''.
Patterns that are not included to the specification, but automatically added because of a reference, will not act as well-formedness constraints and derived features.


#### Models and Partial Models

#### Scopes

#### Solvers and Configuration

#### Generation Task

## Graphical interface
## Command Line Interface
## Visualisation options
## Statistics

