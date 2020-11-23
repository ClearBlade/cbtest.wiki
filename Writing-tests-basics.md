In order to write effective tests, it's important to follow the guidelines:

1. Each test goes in its own Go package.

2. Package and tests should be named to convey what they are testing (e.g. `TestServiceFooResponse`).

3. Test should be as independent as possible (no dependencies between tests).

4. If there are dependencies or commonalities between tests (types, functions, etc),
   these should be extracted into their own "testcommon", "testhelpers", or similar
   packages.

Check the [examples](https://github.com/ClearBlade/cbtest/tree/master/examples)
folder for tests that follow these conventions.

### `system` module

The core and most important module for testing systems is the `github.com/clearblade/cbtest/modules/system` module. It contains
functions for importing, destroying, or using existing systems. Most functions in this module will return an instance of
`*system.EphemeralSystem`, which represents the system we are testing.

### Import a system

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

### Use an existing system

You can use the `Use` or `UseE` functions if you don't want to import your system for testing, either because it takes too long
or because the state of the system you want to test is hard to replicate:

```Go
...
s := system.Use(t) // will panic on failure
...
s, err := system.UseE(t) // will return error on failure
...
```

Note that the functions above will infer the system that is gonna be used based on the config or flags passed to `cbtest` when
it was invoked using `go test`.

### Use or import a system

There's another handy function in the `system` module named `UseOrImport` (and `UseOrImportE`). The function checks if an existing
system info was provided in the config or the flags and does one of two things:

1. Uses the system if the info was provided.

2. Falls back to import the system otherwise.

Usage looks like follows:

```Go
...
s := system.UseOrImport(t, "<PATH-TO-SYSTEM>") // will panic on failure
...
s, err := system.UseOrImportE(t, "<PATH-TO-SYSTEM>") // will return error on failure
...
```

### Destroying a system

Unless we destroy the system explicitly, it will be kept around after the test is over. Therefore we should destroy it as follows:

```Go
...
s := system.UseOrImport(t, "<PATH-TO-SYSTEM>") // or `Import[E]`, `Use[E]`, etc
...
defer system.Destroy(t, s)
...
```

**Note** that external systems (`Use[E]`, `UseOrImport[E]`) will **not** be destroyed by `Destroy`.

### `auth` module

The `github.com/clearblade/cbtest/modules/auth` module contains function registering and logging in as developers, users, devices,
etc.

### Obtaining client from ephemeral system

[clearblade-go-sdk]: https://github.com/clearblade/Go-SDK

In order to log in as a developer into a system from the `system` module, you can use the `LoginAsDev` or `LoginAsDevE`:

```Go
...
devClient := auth.LoginAsDev(t, s) // will panic on failure
...
devClient, err := auth.LoginAsDevE(t, s) // will return error on failure
...
```

The returned client will be a standard [Go SDK][clearblade-go-sdk] developer client.

### What's next?

Most of