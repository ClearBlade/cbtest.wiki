[terratest]: https://github.com/gruntwork-io/terratest

The project structure we following is very similar to the one [Terratest][terratest].
The root folder of the project contains all the main packages for `cbtest`:

- `config` contains the `cbtest` config definition and parsing (file, flags, etc).

- `internal` other packages and definitions internal to `cbtest` (not to be exported).

- `modules` core modules that we can use in our tests.

- `contrib` experimental modules that we can use (but are more prone to change/break).

- `examples` examples for different use cases.

- `provider` defines the interfaces that we use for decoupling config provisioning for
  the modules.

## Notes

### Modules

In General, modules are separated by the domain they operate on (systems, auth,
collection, service, etc). So keep that in mind when exploring what's available.

### Contrib

Also contains modules, but only those that are not considered stable or essential
enough to be included in the core `modules` package. Kinda like a "staging" package
for new modules.
