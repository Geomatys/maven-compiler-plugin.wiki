This page describes behaviors of the compiler plugin that changed in incompatibles way compared to versions 3.
Some projects building successfully with version 3 of the compiler plugin may fail with version 4 because of those changes.
This page describes the proposed changes to apply to a project for fixing those build failures.

# Use of dependencies with automatic names
When a project has a `module-info.java` file but some of its dependencies are not modular JAR files,
the previous version of the compiler plugin was used to apply heuristic rules for deciding whether
to place those dependencies on the class-path or on the module-path.
The heuristic rules were not obvious, and the selected option was not always appropriate for the project.
Since version 4, the heuristic rules have been simplified and can be overripen.
By default, a dependency is placed on `--module-path` if one of the following conditions is true:

* The JAR contains a `module-info.class` entry.
* The JAR contains a `META-INF/MANIFEST.MF` entry with an `Automatic-Module-Name` attribute.

In all other cases, the dependency is placed on `--class-path`.
Note that the same rules are applied in modular and non-modular projects,
i.e., a project without `module-info.java` file may still have a module-path.
This simplification may result in JAR files placed on the class-path when they were previously on the module-path, or conversely.

## Correction if the build fails
Developers are strongly encouraged to specify explicitly where they want their non-modular JAR files to appear in a modular project.
It can be done by setting the type of a dependency to `modular-jar` or `classpath-jar`.
Example:

```xml
<project>
  <dependencies>
    <dependency>
      <groupId>org.codehaus.plexus</groupId>
      <artifactId>plexus-utils</artifactId>
      <version>3.0.24</version>
      <type>modular-jar</type>
    </dependency>
  </dependencies>
</project>
```

Note that specifying the dependency type is usually not needed in other cases
(e.g., non-modular project, or dependencies that are already modular).
It should not be needed neither for dependencies with the runtime scope.


## Chosing the dependency type
If a non-modular dependency is forced to the `modular-jar` type,
Java will automatically infer a module name from the file name.
That module name must be declared in the `module-info.java` file.
For example, for the `plexus-utils` above:

```java
module my.module {
    requires plexus.utils;
}
```

Conversely, if a dependency is forced to the `classpath-jar` type,
then the `module-info.java` is not modified.
Instead, the `pom.xml` file should have the following
(replace `my.module` by the actual project module name):

```xml
<project>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
          <compilerArgs>
            <arg>--add-reads</arg>
            <arg>my.module=ALL-UNNAMED</arg>
          </compilerArgs>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```


# Cannot use `--release` together with `--source` or `--target`
As a general rule, the new compiler plugin does not modify the compiler options specified in the configuration.
This policy may break projects that specify the `<release>` option together with `<source>` and `<target>`.
The previous version of the compiler plugin applied some heuristic rules for deciding which options to pass.
The new version passes all options verbatim, which may result if the following message from the `javac` compiler:

> option --source cannot be used together with --release

## Correction if the build fails
Removes the `<source>` and `<target>` configuration parameters.
They may be specified indirectly through the `maven.compiler.source` and `maven.compiler.target` properties.
If those configuration parameters or properties are inherited from a super-POM that cannot be modified,
clear the `<source>` and `<target>` parameters as below:

```xml
<project>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <configuration>
          <source />
          <target />
          <release>17</release>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```
