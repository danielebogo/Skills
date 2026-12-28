# Git and GitHub

## Skill selection

| Task | Skill |
| --- | --- |
| GitHub CLI queries and operations on issues, pull requests, CI and APIs | `github` |
| IPTVX feature issue and task breakdown | `iptvx:feature-issues` |
| IPTVX pull request creation and review workflow | `iptvx:pull-request` |
| IPTVX release or hotfix preparation | `iptvx:iptvx-release` |

## Git Hygiene

### Commits

- One logical change per commit
- Present tense, imperative: "Add caching" not "Added caching"
- First line ≤50 chars, blank line, then details
- Follow GIT templates if present in the repository

### Branches

- `main` is always deployable
- Feature: `feature/{description}`
- Fix: `fix/{description}`
- Hotfix: `hotfix/{hotfix version}`
- Delete after merge
