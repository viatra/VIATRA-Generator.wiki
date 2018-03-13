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

The configuration language supports the declaration of macros. Currently the following declaration types are supported:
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
<Declaration>:= "type" ID "=" <Value>
<Use>:= ID | <Value>
```

For example, the following declaration introduces a file variable ```LogFile```:
```java
file LogFile = "/outputs/log.txt"
```
From now on, this file can be referred from any part of the document. In this example, multiple generation tasks are using the same log file as output:
```java
generate {
	log = LogFile
}
generate {
	log = LogFile
}
generate {
	log = LogFile
}
```

## Graphical interface
## Command Line Interface
## Visualisation options
## Statistics

