![Bazel logo](docs/img/bazel-logo.png)

# bazel-playground

![build: Bazel](https://img.shields.io/badge/build-bazel-43a047)

Create a dedicated Git branch to setup your Bazel playground environment.

- [intellij-go-source](../../tree/intellij-go-source): Test the Bazel Intellij plugin with a project
  using `go_source` rules.

- [java-coverage-spotbugs](../../tree/java-coverage-spotbugs): Minimal environment to reproduce an issue
  in a Java spotbugs test when using Bazel >= **6.2.0**.

- [internal-package-not-allowed](../../tree/intellij-internal-import): Reproducible environment
  with generated Go file inside an internal Go package. IDEA reports the false positive
  `use of internal package is not allowed` warning.
