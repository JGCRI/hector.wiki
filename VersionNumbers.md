Generally Hector follows [Semantic Versioning](http://semver.org). Briefly, this means that given a version number MAJOR.MINOR.PATCH, we increment the:

- MAJOR version when we make incompatible API, input, or output format changes.
- MINOR version when we add functionality in a backwards-compatible manner. This may change model output format (new variables), or input *format* (new parameters, but old input files still guaranteed to work).
- PATCH version when we make backwards-compatible bug fixes that don't change the output or input format (variables, units, etc). Note however that the input *parameters* or output *results* may change.

**Note** that because Hector is a scientific model, however, our definition of "backward compatible" does *not* mean that the results won't change, only that your previous input files, APIs, and output scripts will still work.

Example  | Version Change
----------------------------------------- | -------------
Internal change, not externally visible   | No change
Bug fix, changes model results  | PATCH
New variable in output stream   | MINOR
New parameter, backward compatible (1) | MINOR
New component, backward compatible (2) | MINOR
New parameter, not backward compatible (3) | MAJOR
New component, not backward compatible (4) | MAJOR
Unit change for parameter or output (5) | MAJOR


1. E.g. `x` was internal, can now be set via input, but if not present the old default value is used.
2. E.g. a new `seaIce` component that doesn't require any inputs (assumes if not present).
3. E.g. a new `x` that is required to run.
4. E.g. a new `seaIce` component that requires inputs.
5. See issue #xx about associating units with input parameters.
