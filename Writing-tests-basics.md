In order to write effective tests, it's important to follow the guidelines:

1. Each test goes in its own Go package.

2. Package and tests should be named to convey what they are testing (e.g. `TestServiceFooResponse`).

3. Test should be as independent as possible (no dependencies between tests).

4. If there are dependencies or commonalities between tests (types, functions, etc), these should be extracted into
their own "testcommon", "testhelpers", or similar packages.

## Import and test system


## Use and test existing system