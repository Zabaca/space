# The space

The space is written in this repository. `README.md` says what is in it.

- **Install first:** `bun install`. No lock file is kept, so do not commit one.
- **Checks:** while working, run `bun run typecheck` and `bun run test` in the folder of each package you changed. From the root they cover all of them, which is for before a version is cut. A change to words alone needs neither. `bun run check:public` runs from the root.
- **Everything here is public,** comments and tests included: use only invented people and companies.
- **Each library is one exact version,** never a range.
- **To cut a version,** raise `version` in `package.json`. GitHub tags it once the tests pass.

Each package's own `CLAUDE.md` or `README.md` says the rest.
