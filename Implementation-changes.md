This page lists some noticeable implementation changes.

## Plexus dependencies removed
The major change is the replacement of Plexus compiler API by the standard `javax.tools.JavaCompiler` API introduced in Java 6.
This changes required an almost full rewrite of the compiler plugin.
Other Plexus dependencies such as `StringUtils` could also be removed because they now have replacements in the standard Java API.

## Heuristic configurations removed
The previous plugin tried to be clever by guessing where to put dependencies (class-path versus module-path)
using heuristic rules based on whether the plugin saw `module-info` files or automatic module names,
by intercepting and modifying the values of user-supplied `--patch-module` compiler arguments,
by adding `--path-module` and `--add-reads <module>=ALL-UNNAMED` arguments on its own initiative, _etc._
The result was saved in a `META-INF/jpms.args` file added to the JAR file.
Those heuristics have been removed from the Maven 4 plugin,
as Maven 4 aims to give configuration control to the users.
The heuristic rules are replaced by:

* Use of artifact `<type>modular-jar</type>` or `<type>classpath-jar</type>` for specfiying where to put a dependency.
* (more to be listed)

## Include/exclude filters
The Plexus scranners used for include/exclude filters have been replaced by `java.nio.file.PathMatcher`.
The set of allowed syntax contains at least "glob" and "regex".
See `FileSystem.getPathMatcher(String)` Javadoc for a description of the "glob" syntax.
If no syntax is specified, then the default syntax is "glob" with the following modification:

* Unless escaped by `\`, all occurrences of the `/` character are replaced by the platform-specific separator.

The list of files to process is built by applying the path matcher on each regular (non directory) files.
The walk in file trees has the following characteristics:

* Symbolic links are followed.
* Hidden files and hidden directories are ignored.

## Incremental compilation
The code for detecting which files to recompile has been rewritten.
The previous code had an issue with list of files generated and compared in one case as absolute files, and in other case as relative files.
Consequently, the plugin always considered that all files changed, which may explain the performance issue reported in
[MCOMPILER-209](https://issues.apache.org/jira/browse/MCOMPILER-209).

The new implementation saves the list of source files, together with their last modification times,
in a binary file with the {@code .cache} extension instead of a text file with the {@code .lst} extension.
This custom binary encoding is more compact than the previous text files (because of less redundancies) and has more information.
The incremental compilation behavior is modified as below:

* Changes in compiler options cause a recompilation of all files. Those changes are detected on a "best effort" basis only.
* By default, addition of new source files does not cause the recompilation of all files, because this is usually not necessary.
* The modification times of source files are compared with the modification times of the same source files during the previous build
  (saved in above-cited binary file), instead of compared with the modification times of the class files.

The last point avoids the problem that the `<createMissingPackageInfoClass>` parameter tried to solve.
Because the new algorithm does not depend on `.class` timestamps, there is no need to force their creation.

If the `<useIncrementalCompilation>` parameter is set to `false`, the plugin does not use the binary cache file
and compare modification times of source files with modification times of class files.
This approach reproduces the previous behavior.

### Detection of changes in dependencies
When checking if a dependency changed, the new implementation compares the JAR timestamps against the start time of
the previous build saved in the binary file instead of comparing against the value given by `session.getStartTime()`.
The reason for this change is as below:

* Consider a project with 3 modules named _A_, _B_ and _C_ where modules _B_ and _C_ depend on module _A_.
* Module _A_ is modified and `mvn install` is executed on the command-line.
* `A.jar` get a modification time which is after the build start time.
  Module _B_ and _C_ detect that fact and perform a "clean and build all".
  This is the current behavior of Maven 3 incremental compilation.

But let assume that the compilation failed in module _B_ because of the change in _A_.
The developer fixes the compilarion error in _B_, then executes `mvn install` a second time:

* Compilation of _A_ is skipped because nothing changed. Consequently, the timestamp of `A.jar` is unchanged.
* With the Maven 3 implementation, module _C_ will not detect that module _A_ changed because the modification time
  of `A.jar` is before the second build start time.

By using the timestamp saved in the binary file instead, the new algorithm will detect that `A.jar` has been
updated since the last build of _C_.

## Compiler options validation
The way to handle compiler options has been modified.
Previously, the Maven plugin validated some options before to pass them to the compiler.
For example, if the `<debuglevel>` value contains anything else than `lines`, `vars` or `source`, the plugin raised an error.
The intend was to provide more informative message.
But in the `javax.tools.JavaCompiler` interface, there is an API telling us whether an option is supported.
Therefor, the new plugin version first asks to the compiler whether the option is supported,
and only if the compiler said "no", the validation is performed for producing the error message.
Consequently, if the compiler claims to support the `-g:foo` option,
then the plugin will no longer block the use of the `foo` value in `<debuglevel>` even if the plugin does not know that value.

## Package-info generation
In the `<createMissingPackageInfoClass>` is set to `true`, the previous plugin generated a `package-info.class` file using a byte code generator.
The new plugin does not use byte code generator anymore.
Instead, the `-Xpkginfo:always` compiler option is added if the compiler supports that extra option.
If the extra option is not supported, then a warning is logged and no option is added.

## `jpms.args` generation
The `META-INF/jpms.args` file is no longer generated.

## Miscellaneous
The plugin prints a replacement proposal when a deprecated option is used and a replacement exists.
The proposal is shown as an XML snippet for POM configuration.
The Maven compiler plugin version shown in the snippet is fetched from `META-INF/MANIFEST.MF`
instead of `META-INF/maven/org.apache.maven.plugins/maven-compiler-plugin/pom.properties`.
