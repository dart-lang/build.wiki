# Output Restrictions

A `Builder` must have outputs that are known statically based on input paths and file extensions. For example an input named `foo.dart` always results in an output named `foo.something.dart`. Builders are not allowed to read the input in order to determine outputs. The only outputs that can be produces are those which share a file base name with an input.

Having a predictable set of outputs allows:

- Ability to reason about builds. We've found that arbitrarily complex builds tend to become difficult to debug.
- Compatibility with a wide set of build systems. A Builder that follows these restrictions can run within `pub` as a transformer, in a tool against the files on disk, or in a powerful build system like [bazel](https://bazel.build)

## Configuring outputs

Each `Builder` implements a property `buildExtensions` which is a `Map<String, List<String>>` to configure what outputs are created for 1 or more input extensions. For example with the configuration `{'.dart': ['.foo.dart']}` all Dart files in the build will be passed as a primary input, and each build step may produce a single asset. For the primary input `some_library.dart` the allowed output is `some_library.foo.dart`. Only assets which will produce at least one output will trigger a build step.

If a `Builder` has an empty string key in `buildExtensions` then every input will trigger a build step, and the expected output will have the extension appended. For example with the configuration `{'': ['.foo', '.bar']}` all files will be passed as a primary input, and each build step may produce two assets. For the primary input `some_file.txt` the allowed outputs are `some_file.txt.foo` and `some_file.txt.bar`.

## Working around the restrictions

Often codegen is used to build Dart code - in these cases we can usually generate all of the code in a single file. Dart does not have restrictions like Java does - we don't need a 1:1 mapping between files and classes.

If it's not possible to generate the output into a set of files known ahead of time it's possible to write them to a single archive.