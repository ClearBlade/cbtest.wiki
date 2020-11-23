[terratest]: https://github.com/gruntwork-io/terratest

The project structure we following is very similar to the one [Terratest][terratest]. The root folder of the project
contains all the main packages for `cbtest`:

- `config` contains the `cbtest` config definition and parsing (file, flags, etc).

- `internal` other packages and definitions internal to `cbtest` (not to be exported).

- `modules` core modules that we can use in our tests.

- `contrib` experimental modules that we can use (but are more prone to change/break).

- `examples` examples for different use cases.

- `provider` defines the interfaces that we use for decoupling config provisioning for the modules.

