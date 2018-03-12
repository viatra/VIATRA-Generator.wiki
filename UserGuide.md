# VIATRA Solver: User Guide

## Outline

This page provides a short user guide for using VIATRA Solver. The framework offers three methods to configure and execute model generation tasks: 
- **Eclipse plug-in:** In this mode the framework can be operated directly from the target modeling environment by installing it as an additional Eclipse plug-in. The model generator is configured with a high level configuration script file, which can be edited in a rich textual editor with content assist and validation. All metamodels and validation rules available in the editor can also be used to configure the model generator. The generation is initiated via the user interface. Recommended for prototyping the configuration file and supporting the language development.
- **Standalone Java application:** The framework runs as a standalone java application without the eclipse platform, so it can be run from command line. The framework is configured by the same configuration file, but there is no editor support in this mode. The metamodels and validation rules are referred as files. Recommended for using the generator in a toolchain.
- **Solver API:** And finally, _translation_, _solver _and _visualization _components can be configured and combined to build your custom generation process. Recommended for creating a custom generation process for a selected domain, or for calling graph generation in an algorithm.

## Configuration Editor
## Configuration File
## Visualisation options
## Statistics

