# Chocolatine

## Project overview

Chocolatine is an EPITECH DevOps project focused on Continuous Integration (CI) using GitHub Actions.

The objective is to automate the compilation, testing and code quality checks of Infinite Calc, an arbitrary-precision calculator available in C and TypeScript.

## Continuous Integration

The workflow is located in `.github/workflows/chocolatine.yml` and is automatically triggered on every push.

### Check CLI

- Install the required C dependencies.
- Build the application with `make`.
- Run unit tests with `make tests_run`.
- Check code quality with `make lint`.

### Check GUI

- Configure Node.js 24.
- Install dependencies with `npm ci`.
- Build the application with `npm run build`.
- Run unit tests with `npm test`.
- Check code quality with `npm run lint`.

### Push to mirror

The mirroring job runs only when both application jobs succeed.

The complete Git history is retrieved before synchronizing the source repository with the mirror repository.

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
- YAML
- Ubuntu
- SSH
- C
- TypeScript
- Criterion
- Vitest
- Clang-Tidy
- ESLint

## Author

Philipine Langarel - EPITECH
