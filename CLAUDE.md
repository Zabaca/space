# The space

The space is written in this repository. `README.md` says what is in it.

- **Install first:** `bun install`. No lock file is kept, so do not commit one.
- **Checks:** `bun run typecheck`, `bun run test`, `bun run check:public`.
- **Everything here is public,** comments and tests included: use only invented people and companies.
- **Each library is one exact version,** never a range.
- **To cut a version,** raise `version` in `package.json`. GitHub tags it once the tests pass.

Each package's own `CLAUDE.md` or `README.md` says the rest.
