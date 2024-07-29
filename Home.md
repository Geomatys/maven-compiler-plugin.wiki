# Compiler plugin for Maven 4

This is a proposed rewriting of the Maven compiler plugin.
This work is for Maven 4 only, the plugin for Maven 3 will stay unaffected.
This work uses the standard `javax.tools.JavaCompiler` interface instead of the Plexus compiler.
The use of the standard interface gives access to module-specific methods.
A major goal of this work is to improve the support of Java Module System in Maven.

## Content
* [Changes in compiler parameters](Changes-in-compiler-parameters)
* [Changes in implementation](Implementation-changes)
* [Changes in tests](test-changes)

## Source code
* [Main branch](https://github.com/Geomatys/maven-compiler-plugin)
  (require Maven 4 for building. Integration tests do not yet pass)
