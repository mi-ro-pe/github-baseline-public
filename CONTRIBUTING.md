# Contributing

## Branching strategy

This repository follows a Gitflow-based workflow.

### Permanent branches

- main: stable releases
- develop: integration and development (default branch)

### Temporary branches

- feature/*: new features
- bugfix/*: development bug fixes
- release/*: release preparation
- hotfix/*: urgent production fixes

## Workflow

1. Update develop.
2. Create a feature or bugfix branch from develop.
3. Implement and test the changes.
4. Commit and push the branch.
5. Open a pull request targeting develop.
6. Review, test and merge the pull request.
7. Delete the temporary branch after merging.

## Releases

Release branches originate from develop.
Completed releases are merged into main and develop.
Release versions are tagged on main.

## Security

- Never commit credentials, tokens or private keys.
- Review changes before committing.
- Use the configured GitHub noreply email address.
