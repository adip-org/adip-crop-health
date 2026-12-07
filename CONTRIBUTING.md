# Collaboration rules
- Branches: `main`, `develop`, `feature/*`, `bugfix/CR-xxx`, `hotfix/*`.
- Feature branches start from `develop` and merge through a reviewed pull request.
- No direct commits to `main` or `develop`.
- At least one peer review. The reviewer must not be the author.
- Reviewers use the checklist in Appendix C of the SCM document.
- CI must pass once CI exists.
- Commit types: feat, fix, docs, refactor, test, chore.
- List the CI IDs affected in the pull request description, and in commit messages
  that change a CI.
- Use merge commits (not squash) so the commit history stays as evidence.
- Never commit secrets or personal data.
