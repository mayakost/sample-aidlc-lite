# Contributing Guidelines

Thank you for your interest in contributing to AI-DLC Lite!

## Getting Started

1. Fork the repository and clone your fork locally.
2. Install prerequisites listed in [README.md](README.md#prerequisites).
3. Copy the AI-DLC Lite rules into a test project following the platform-specific setup instructions in the README.
4. Open an issue before starting significant work so we can align on approach.

## Running Tests

This project contains AI agent rules rather than executable code, so testing is manual:

1. Apply your changes to a supported platform (e.g., Amazon Q Developer, Kiro, Claude Code).
2. Run at least one end-to-end workflow using `"Using AI-DLC, ..."` to trigger the workflow.
3. Verify the expected behavior at each phase (Inception, Construction).
4. Document what you tested and on which platform in your pull request.

## Opening a Pull Request

1. Work from the latest `main` branch: `git checkout main && git pull`.
2. Create a focused branch: `git checkout -b feat/my-change`.
3. Commit using [conventional commits](https://www.conventionalcommits.org/) (e.g., `feat:`, `fix:`, `docs:`).
4. Push and open a PR against `main`, describing what changed and how you tested it.
5. Respond to review feedback promptly.

## Security Issues

Report potential security vulnerabilities via the [AWS vulnerability reporting page](http://aws.amazon.com/security/vulnerability-reporting/) — do not open a public GitHub issue.

## License

See [LICENSE](LICENSE). By contributing you confirm that your contribution may be used under the same license.
