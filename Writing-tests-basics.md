In order to write effective tests, it's important to follow the guidelines:

1. Each test goes in its own Go package.

2. Package and tests should be named to convey what they are testing (e.g. `TestServiceFooResponse`).

3. Test should be as independent as possible (no dependencies between tests).

4. If there are dependencies or commonalities between tests (types, functions, etc), these should be extracted into
their own "testcommon", "testhelpers", or similar packages.

Check the [examples](https://github.com/ClearBlade/cbtest/tree/master/examples) folder for tests that follow these conventions.

### `system` module

The core and most important module for testing systems is the `github.com/clearblade/cbtest/modules/system` module. It contains
functions for importing, destroying, or using existing systems.

### Import and test system

In order to import a system for testing use the `Import` or `ImportE` functions in the `system` module:

```Go
...
s := system.Import(t, "<PATH-TO-SYSTEM>") // will panic on failure
...
s, err := system.ImportE(t, "<PATH-TO-SYSTEM>") // will return error on failure
...
```

A common convention in all the modules is to suffix a function with `*E` to indicate that it returns an error on failure instead
of panicking and failing the test right away.


### Use and test existing system

If you don't want to import a system because it takes too long, or because you have a system that is already running that you
want to test, you can use the `Use` or `UseE` functions instead:

```Go
...
s := system.Use(t) // will panic on failure
...
s, err := system.UseE(t) // will return error on failure
...
```

Note that the functions above will infer the system that is gonna be used based on the config or flags passed to `cbtest` when
it was invoked using `go test`.