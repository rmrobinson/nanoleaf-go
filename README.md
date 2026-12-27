# nanoleaf-go

This package provides a convenience wrapper for interfacing with the Nanoleaf API. This package currently implements:

- getting and setting light panel state
- retrieving configured effects

It does not yet support creating or manipulating effects.

## Development

Run `make check` before opening a pull request; it runs the same checks as CI.

To release, run the **Release** workflow from `master` with the new version, such as `v0.1.0`. It checks the version against API changes, reruns CI, then creates the tag and GitHub release.
