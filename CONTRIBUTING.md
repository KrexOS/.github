# Contributing

Thank you for your interest in contributing. This guide applies to all repositories in the organization unless a repository provides its own.

## Before You Start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Search existing issues and pull requests to avoid duplicates.
- For significant changes, open an issue first to discuss the approach.

## Reporting Issues

Use the issue forms:

- **Bug report** for incorrect or unexpected behavior.
- **Feature request** for new functionality or improvements.

For security vulnerabilities, do **not** open a public issue. See [SECURITY.md](SECURITY.md).

## Development Workflow

1. Fork the repository and clone your fork.
2. Create a branch from `main`:

    ```bash
    git checkout -b type/short-description
    ```

3. Make focused changes. Keep each pull request to one logical change.
4. Build and test your changes. For kernel and boot changes, verify behavior in an emulator, and on real hardware where relevant.
5. Commit using the conventions below.
6. Push your branch and open a pull request.

## Branch Naming

Use a type prefix followed by a short description:

| Prefix | Use |
| --- | --- |
| `feat/` | New functionality |
| `fix/` | Bug fixes |
| `docs/` | Documentation only |
| `refactor/` | Code changes without behavior change |
| `chore/` | Build, tooling, maintenance |

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org):

```text
type(scope): short imperative summary
```

Examples:

```text
feat(mm): add physical page frame allocator
fix(boot): correct stack alignment before kernel entry
docs(readme): clarify build requirements
```

## Coding Guidelines

- Follow the existing style and conventions of the repository.
- Keep low-level and architecture-specific code isolated and clearly marked.
- Comment the reasons for non-obvious logic, especially around hardware behavior, memory, and concurrency.
- Do not introduce new dependencies or toolchain requirements without discussion.

## Pull Request Checklist

- The change builds cleanly with no new warnings.
- The change has been tested and the results are described in the pull request.
- Documentation is updated where behavior or interfaces changed.
- The pull request description follows the template.

## Review Process

Maintainers review pull requests as time allows. Expect feedback and requests for changes. Pull requests may be closed if inactive for an extended period.

## License

By contributing, you agree that your contributions will be licensed under the license of the repository you are contributing to.
