Generally Hector follows [Semantic Versioning](http://semver.org). Briefly, this means that given a version number MAJOR.MINOR.PATCH, we increment the:

- MAJOR version when we make incompatible API, input, or output format changes.
- MINOR version when we add functionality in a backwards-compatible manner. This may change model output format (new variables), or input *format* (new parameters, but old input files still guaranteed to work).
- PATCH version when we make backwards-compatible bug fixes that don't change the output or input format (variables, units, etc). Note however that the input *parameters* or output *results* may change.

Note that 

Example  | Version Change
----------------------------------------- | -------------
Internal change, not externally visible   | No change
Bug fix, changes model results  | PATCH
New variable in output stream   | MINOR
New parameter, backward compatible (1) | MINOR


(1) For example, `x` was internal, now can be set via input, but if not present the old default value is used.

