
Tests written using `cbtest` can be run using `go test` as follows:

```
go test -v <PATH-TO-TEST>
```

If you want to pass extra flags (because either `cbtest` or the test itself)
requires them) you can run:

```
go test -v <PATH-TO-TEST> -args <OTHER-FLAGS>
```

Note that the `-v` flag is only needed if you want verbose output.

### Running tests in parallel

Consider the following directory structure for our tests:

```
tests/

    foo_test/
        foo_test.go

    bar_test/
        bar_test.go

    baz_test/
        baz_test.go
```

Executing `go test -v tests/...` will run each package (`foo_test`, `bar_test`,
`baz_test`) in **parallel**, while each test inside a package will be run
**sequentially**.

Something to keep in mind is that Go will only run one package per cpu-core,
therefore, if you have 8 cores (`GOMAXPROCS`) only 8 package tests will be run
in parallel. This can be overriden by using the `-p` flag:

```
go test <PATH-TO-TEST> -p <NUM-PARALLEL> - args <OTHER-FLAGS>
```

### Other test runners

[ginkgo]: https://github.com/onsi/ginkgo
[ginkgo-example]: https://github.com/ClearBlade/cbtest/tree/master/examples/ginkgo_test

`cbtest` defines the `cbtest.T` interface, which is compatible with the standard
`go test` and other frameworks that accept similar interfaces:

- [Ginkgo][ginkgo]: can be used by passing `GinkgoT()` to `cbtest` instead of
  `t *testing.T`. Check the [Ginkgo example][ginkgo-example] for reference.
