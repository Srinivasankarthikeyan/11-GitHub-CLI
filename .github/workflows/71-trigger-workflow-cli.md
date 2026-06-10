# 71. Trigger Workflows via CLI

You can trigger workflows that have the `workflow_dispatch` event using the GitHub CLI.

## Commands

### Trigger a workflow
```bash
gh workflow run <workflow-id-or-filename>
```

### Trigger with inputs
```bash
gh workflow run deploy.yml -f environment=production -f force=true
```

### View workflow runs
```bash
gh run list --workflow deploy.yml
```

## Exam Tips
- **Event Requirement**: Only workflows with `workflow_dispatch` (or `repository_dispatch`) can be triggered manually via CLI.
- **Filtering**: Use `-f` or `--field` to pass inputs to the workflow.
- **Reference**: You can specify a branch using `--ref <branch-name>`.
