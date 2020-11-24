
In order to write effective tests, it's important to follow the guidelines:

1. Each test goes in its own Go package.

2. Package and tests should be named to convey what they are testing (e.g. `TestServiceFooResponse`).

3. Test should be as independent as possible (no dependencies between tests).

4. If there are dependencies or commonalities between tests (types, functions, etc),
   these should be extracted into their own "testcommon", "testhelpers", or similar
   packages.

Check the [examples](https://github.com/ClearBlade/cbtest/tree/master/examples)
folder for tests that follow these conventions.

### Creating and destroying a system

Most test will either import or use an existing system, and destroy it or close it once
the test is over. To that end, we can use the `github.com/clearblade/cbtest/modules/system`
module.

To use or create a system:

```Go
...
s := system.UseOrImport(t, "<PATH-TO-SYSTEM>") // will panic on failure
...
s, err := system.UseOrImportE(t, "<PATH-TO-SYSTEM>") // will return error on failure
...
```

The statement above will use an existing system if the info is provided, otherwise,
it will import the system located at the given path. To close it or destroy it once
we are done with the test, we usually follow the creation statement with:

```Go
...
defer system.Close(t, s)
...
```

Which will close the system once the current function returns (usually the test
function). The behavior of `Close[E]` changes depending on the system (external
vs. imported) and the action we were trying to take when executing the test.
For instance:

- An external system (`Use`) will be closed, never destroyed.

- An imported system that we are trying to save (`-cbtest.config-out` flag) will
  be kept, not destroyed.

- An imported system in all other cases will be destroyed.

#### Using an existing system

In order to run a test against an existing system we need two things:

1. Provide the system information (key, secret, credentials, etc) from either the
   config file, the flags, or both.

2. Make sure the test is using `Use[E]` or `UseOrImport[E]`.

If those two conditions are met, the test will use an existing system instead of
trying to import it.

#### Importing into a new system

Similar to using an existing system, the following conditions need to be met:

1. Provide no system info.

2. The tests is using either `Import[E]` or `UseOrImport[E]`.

### Obtaining client from ephemeral system

[clearblade-go-sdk]: https://github.com/clearblade/Go-SDK

In order to log in as a developer into a system from the `system` module, you can use the
`LoginAsDev[E]` from the `github.com/clearblade/cbtest/modules/auth` module:

```Go
...
devClient := auth.LoginAsDev(t, s) // will panic on failure
...
devClient, err := auth.LoginAsDevE(t, s) // will return error on failure
...
```

The returned client will be a standard [Go SDK][clearblade-go-sdk] developer client.

### Assertions

[modules]: https://github.com/ClearBlade/cbtest/tree/master/modules
[testify]: https://github.com/stretchr/testify#assert-package

For assertions we recommend using the `assert` or `require` packages from the
[testify library][testify]. However, some modules will include assertion functions
that can make the tests more readable in some cases.

For example, the `github.com/clearblade/cbtest/modules/service` module contains a
function for checking that the response from a service is what we were expecting:

```Go
...
resp, err := devClient.CallService(s.SystemKey(), "<SERVICE-NAME>", <SERVICE-PAYLOAD>, <LOG-TRUE-FALSE>)
require.NoError(t, err)
...
service.AssertResponseEqual(t, <EXPECTED>, resp)
...
```

Please refer to each of the [modules][modules] for more information.
