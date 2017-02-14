# Output Restrictions

A `Builder` must have outputs that are known statically based on inputs. Typically these are based on extensions, for example an input named `foo.dart` always results in an output named `foo.something.dart`. Builders are not allowed to read the input in order to determine outputs.

Having a predictable set of outputs allows:

- Ability to reason about builds. We've found that arbitrarily complex builds tend to become difficult to debug.
- Compatibility with a wide set of build systems. A Builder that follows these restrictions can run within `pub` as a transformer, in a tool against the files on disk, or in a powerful build system like [bazel](https://bazel.build)

## Working around the restrictions

Often codegen is used to build Dart code - in these cases we can usually generate all of the code in a single file. Dart does not have restrictions like Java does - we don't need a 1:1 mapping between files and classes.

If it's not possible to generate the output into a set of files known ahead of time it's possible to write them to a single archive.