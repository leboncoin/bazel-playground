![Bazel logo](docs/img/bazel-logo.png)

# bazel-playground - Intellij / import internal package with generated files

![build: Bazel](https://img.shields.io/badge/build-bazel-43a047)

When we have a go_library Bazel rule with generated Go files and when this library
is an internal library, then the IDE reports a false positive error:

![use-internal-pkg-not-allowed](docs/img/use-internal-pkg-not-allowed.png).

Steps to reproduce:

- Install [Bazel plugin](https://plugins.jetbrains.com/plugin/8609-bazel-for-intellij)
- Launch Intellij IDEA UE / Goland + `Import Bazel Project` > Select your workspace location >
  `Import project view file` > `.bazelproject` > Create
- Open `foo/main.go`

---

- Bazel plugin issue: https://github.com/bazelbuild/intellij/issues/5901
- Go plugin issue: https://youtrack.jetbrains.com/issue/GO-18274
