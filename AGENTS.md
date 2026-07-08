# Repository conventions

This file documents conventions for contributors and coding agents working in this repository.

## Code style
- CommonJS modules (`require` / `module.exports`), two-space indentation.
- Prefer small, single-purpose functions and clear variable names.
- Keep the public API of `index.js` stable.

## Testing
- Run `npm test` before opening a pull request.
- Every behavioral change to `index.js` should have a matching assertion in `test.js`.

## Continuous build tagging
To make it easy to find the most recently built revision, this project keeps a
lightweight `ci-build-marker` tag pointing at the latest built commit. This
tag is automatically updated by the CI system on every successful build of the
`main` branch.
