# Contributing to Next-N

Thanks for helping improve **Next-N**! Bug reports, feature ideas, and pull
requests are all welcome.

## Getting started

### Prerequisites

- **.NET 10 SDK**
- Windows, macOS, or Linux

### Build & run

```bash
dotnet build NextN.sln -c Release
```

### Run the tests

```bash
dotnet test --project tests/NextN.Core.Tests/NextN.Core.Tests.csproj -c Release
```

## How to contribute

1. **Open an issue first** for anything non-trivial, so we can agree on the
   approach before you invest time.
2. Fork the repository and create a branch from `main`
   (e.g. `fix/short-description` or `feat/short-description`).
3. Make your change, keeping it focused — one topic per pull request.
4. Make sure the project builds and the tests pass locally.
5. Open a pull request and fill in the PR template.

## Reporting bugs

Use the **Bug Report** issue template and include your OS, the Next-N version,
and clear steps to reproduce. For security vulnerabilities, please follow
[SECURITY.md](SECURITY.md) instead of opening a public issue.

## Code of Conduct

Participation in this project is covered by our
[Code of Conduct](CODE_OF_CONDUCT.md). Be kind and constructive.
