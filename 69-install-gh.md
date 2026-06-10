# 69. Install and Use GitHub CLI (gh)

The GitHub CLI (`gh`) is a powerful tool for interacting with GitHub from your terminal or within GitHub Actions.

## Installation
While `gh` is **pre-installed** on all GitHub-hosted runners (Ubuntu, Windows, macOS), you might need to install it locally for development.

- **macOS**: `brew install gh`
- **Windows**: `winget install --id GitHub.cli`
- **Linux**: See [official instructions](https://cli.github.com/).

## Using `gh` in GitHub Actions
In a workflow, you don't need to install it. You can call it directly. However, you must provide authentication, usually via the `GITHUB_TOKEN`.

### Example Command
```bash
gh issue list --repo $GITHUB_REPOSITORY
```

## Key Exam Concepts
1. **Pre-installed**: `gh` is available by default on GitHub-hosted runners.
2. **Authentication**: Uses `GITHUB_TOKEN` or a custom PAT via the `GH_TOKEN` environment variable.
3. **Scopes**: The `GITHUB_TOKEN` needs appropriate permissions (e.g., `issues: read`, `pull-requests: write`) to perform specific CLI tasks.
