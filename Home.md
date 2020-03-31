# OTest2 home

_OTest2_ is a small C++ framework designated for writing of any kind automated tests (unit tests, integration tests, etc.). Its design is derived from an older project of mine written while I was working in [Aveco](http://www.aveco.com/) - that's the 2 in the name. As far as I know the original project is still in use.

The framework follows several design goals:
1. getting rid of boiler plate code,
2. being extensible for different development environments
3. and basic usability in IDEs.

The first goal is reached by a pre-processor based on the [libclang](https://clang.llvm.org/docs/Tooling.html) which offers a full C++ parser. The OTest2 test descriptions are valid C++ sources extended by some annotations (the annotations are hidden in macros). These files are parsed by the pre-processor and transformed into  C++ sources extended by all needed service code like filling filenames and line numbers into assertions, enveloping of testing code into classes, registration of factory functions of suites and cases or distribution of fixture variables between testing objects.

In the sake of the second goal, the framework allows to make own implementation of several crucial parts: user can define own assertions, own catcher of unhandled exceptions, own main loop or own test reporter. So the framework can be easily integrated into your specific development environment.

The last goal means working IDE functions like code assistance with the test DSL files. The test files are valid C++ code so everything works instantly.
