[terratest]: https://github.com/gruntwork-io/terratest

The project structure we following is very similar to the one [Terratest][terratest] uses:

- Root folder contains main packages.

- `config` package contains the `cbtest` config definition and parsing (file, flags, etc).

- `modules` package contains core modules that we can use in our tests.

- `contrib` package contains experimental modules that we can use (but are more prone to change/break).

- `examples` package contains all the examples for different use cases.