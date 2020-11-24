
The best reference for the configuration options is the `config` package,
as it contains the structure and the flags the `cbtest` parses. However,
in this section we provide some general information that might be helpful.

A sample configuration file looks like follows:

```json
{
  "platformUrl": "https://INSTANCE.clearblade.com",
  "messagingUrl": "INSTANCE.clearblade.com:1883",
  "registrationKey": "some-registration-key",
  "systemKey": "abc123abc123abc123abc123abc123",
  "systemSecret": "ABC123ABC123ABC123ABC123ABC123",
  "developer": {
    "email": "some-email@email.com",
    "password": "some-password"
  }
}
```

### Specifying configuration

`cbtest` will use a default configuration, and then read the overrides from a
config file or the CLI flags that we pass when we execute a test using `go test`,
with the flags taking precedence over the config file.

The configuration file can be specified using the `-cbtest.config` flag:

```
go test -v <PATH-TO-TEST> -args -cbtest.config <PATH-TO-CONFIG>
```

We can read the configuration from a config file, and override only the system key and secret as follows:

```
go test -v <PATH-TO-TEST> -args -cbtest.config <PATH-TO-CONFIG> -cbtest.system-key <SYSTEM-KEY> -cbtest.system-secret <SYSTEM-SECRET>
```

If you want to see what other flags are available you can run:

```
go test -v <PATH-TO-TEST> -args -h
```

Most flags specific to `cbtest` will be prefixed with `cbtest.*`.
