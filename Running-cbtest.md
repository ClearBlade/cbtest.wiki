
Tests written using `cbtest` can be run using `go test` as follows:

```
go test -v <PATH-TO-TEST>
```

If you want to pass extra flags (because either `cbtest` or the test itself)
requires them) you can run:

```
go test -v <PATH-TO-TEST> -args <OTHER-FLAGS>
```

### Specifying configuration

`cbtest` will use a default configuration, and read its overrides from a config
file or the CLI flags that we pass when we execute a test using `go tests` (with
the flags taking precedence over the config file).

The configuration file can be specified using the `-cbtest.config` flag:

```
go test -v <PATH-TO-TEST> -args -cbtest.config <PATH-TO-CONFIG>
```

If you want to see what other flags are available you can run:

```
go test -v <PATH-TO-TEST> -args -h
```

Most flags specific to `cbtest` will be prefixed with `cbtest.*`.
