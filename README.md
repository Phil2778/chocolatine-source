# Chocolatine

## Project overview

Chocolatine is an EPITECH DevOps project focused on Continuous Integration (CI) using GitHub Actions.

The objective is to automate the compilation, testing, code coverage and code quality checks of Infinite Calc, an arbitrary-precision calculator available in C and TypeScript.

## Continuous Integration

The workflow is located in `.github/workflows/chocolatine.yml` and is automatically triggered on every push.

The CLI and GUI jobs run in parallel. Each job has a timeout of 10 minutes to prevent excessively long executions.

### Check CLI

- Install the required C dependencies.
- Build the application with `make`.
- Run unit tests with `make tests_run`.
- Generate a coverage report with `make coverage`.
- Check code quality with `make lint`.

### Check GUI

- Configure Node.js 24.
- Restore the npm dependency cache.
- Install dependencies with `npm ci`.
- Build the application with `npm run build`.
- Run unit tests with `npm test`.
- Generate a coverage report with `npm run coverage`.
- Check code quality with `npm run lint`.

### Code coverage

Code coverage measures how much of the instrumented source code is executed during unit tests.

- C: 300 out of 316 measurable lines covered (94.94%).
- TypeScript: 99.23% line coverage.
- 41 unit tests per application.

These results were obtained during local testing. Coverage reports are also generated during CI executions.

### Dependency caching

The TypeScript job uses `actions/cache@v4` to cache the npm download directory (`~/.npm`).

The cache key is based on the runner operating system and the hash of `gui/package-lock.json`.

Dependencies are still installed with `npm ci` to ensure reproducible installations.

### Push to mirror

The mirroring job runs only when both application jobs succeed and the workflow is executed in the source repository.

The complete Git history is retrieved before synchronizing the source repository with the mirror repository.

## Local development

### C application

From the repository root:

```bash
cd cli
make
make clean
make tests_run
make coverage
make lint
```

The `make clean` command removes previous coverage data to prevent conflicts between test executions.

### TypeScript application

From the repository root:

```bash
cd gui
npm ci
npm run build
npm test
npm run coverage
npm run lint
```

## Repositories

- Source: `chocolatine-source`
- Mirror: `chocolatine-mirror`

GitHub Actions is disabled on the mirror repository to prevent unnecessary workflow executions.

## Security

SSH authentication is configured using a dedicated key pair.

The private key is stored in the GitHub Actions secret `GIT_SSH_PRIVATE_KEY` and is never included in the source code.

SSH host verification is currently disabled due to host verification failures encountered during testing. This is a known security limitation.

## Technologies

- Git and GitHub
- GitHub Actions
- GitHub Actions Cache
- YAML
- Ubuntu
- SSH
- C
- TypeScript
- Node.js
- npm
- Criterion
- Vitest
- Gcovr
- LLVM
- V8 Coverage
- Clang-Tidy
- ESLint

## Author

Philipine Langarel - EPITECH