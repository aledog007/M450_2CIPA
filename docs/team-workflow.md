# Team Workflow

This document describes how our team (Samuel, Alessio, Sebastian) works together on the
IPA Criteria Calculator: branches, commits, pull requests, code reviews and issues.

Diagrams of the workflow: [assets/workflow-diagram.md](assets/workflow-diagram.md)

---

## 1. Branching Strategy

`main` is protected and always contains the reviewed, working state of the project.
**Pushing directly to `main` is not allowed.** Every change goes through a branch and a pull request.

### Branch naming

Format: `<prefix>/<short-name>`, lowercase, words separated by `-`.

| Prefix      | Used for                                         | Example                   |
|-------------|--------------------------------------------------|---------------------------|
| `feature/`  | New functionality                                | `feature/person-api`      |
| `fix/`      | Bug fixes                                        | `fix/grade-rounding`      |
| `docs/`     | Documentation only                               | `docs/team-workflow`      |
| `test/`     | Adding or changing tests only                    | `test/criteria-api`       |
| `ci/`       | Pipeline / GitHub Actions changes                | `ci/add-linter`           |
| `refactor/` | Restructuring code without changing its behavior | `refactor/grade-service`  |

If an issue names a branch in its `## Branch` section, use exactly that name.

### Lifecycle of a branch

1. Update your local `main`: `git checkout main` and `git pull`
2. Create the branch from `main`: `git checkout -b feature/person-api`
3. Commit in small steps and push regularly: `git push -u origin feature/person-api`
4. Open a pull request into `main`
5. After the merge, delete the branch

---

## 2. Commit Message Conventions

Commit messages are written in **English** and follow
[Conventional Commits](https://www.conventionalcommits.org/). **Every commit references its issue number.**

Format:

```
<type>(<scope>): <short description> (#<issue>)
```

Examples:

```
feat(backend): add person API (#9)
fix(frontend): show correct grade after reload (#15)
docs: add team workflow documentation (#3)
test(backend): add unit tests for grade calculation (#16)
ci: run linter on every push (#18)
```

### Types

| Type       | Meaning                                       |
|------------|-----------------------------------------------|
| `feat`     | New functionality                             |
| `fix`      | Bug fix                                       |
| `docs`     | Documentation                                 |
| `test`     | Tests                                         |
| `ci`       | Pipeline / GitHub Actions                     |
| `refactor` | Code change without new behavior              |
| `chore`    | Maintenance (dependencies, config, cleanup)   |

### Scopes

Optional; the same as our labels: `frontend`, `backend`, `database`, `auth`, `devops`.

### Rules

- Short description in imperative mood ("add", not "added"), lowercase, no period at the end
- One logical change per commit
- Only exception to the issue number: the daily progress screenshot (see [Daily progress screenshot](#daily-progress-screenshot))
- Commit after every finished work step, so everyone always has the current state

---

## 3. Pull Request Process

1. **Open the PR** from your branch into `main` as soon as the work is ready for review.
2. **Title** follows the commit convention, e.g. `feat(backend): add person API (#9)`.
3. **Description** contains:
   - What was changed and why
   - How it was tested
   - `Closes #<issue>`, so the issue is closed automatically on merge
4. **Request a review** from at least one other team member.
5. **Address feedback** with new commits on the same branch.
6. **Check the pipeline:** all CI checks (build, linter, tests) must be green.
   A PR with a failing pipeline is not merged. This applies as soon as the pipeline exists (#18).
7. **Merge** with a **merge commit** once the PR is approved and the pipeline is green.
8. **Delete the branch** after the merge.

---

## 4. Code Review Rules

- Every PR needs **at least 1 approval** from a project member other than the author.
- A PR is only merged when the **CI pipeline is green**. The reviewer does not approve a PR with failing checks.
- The author does not approve or merge their own PR without that approval.
- The reviewer checks:
  - Does the change fulfill the acceptance criteria of the issue?
  - Is the code understandable and clean (naming, no dead code, no duplicates)?
  - Are there tests for the new functionality?
  - Are there no secrets (passwords, API keys) in the code?
- Feedback is specific and friendly. If something must change, use **Request changes**;
  otherwise use **Approve**.
- Questions and discussions stay in the PR, so everyone can follow them later.

---

## 5. Issue Workflow

We do not use a project board. **The GitHub issue list is our task list.**
The status of a task can be seen from the issue itself (assignee, linked PR, open/closed).

### Structure of an issue

Each issue contains:

- `## Description`: what has to be done
- `## Acceptance Criteria`: checklist that defines when the issue is done
- `## Prerequisites`: issues that must be finished first
- `## Branch`: the branch name for this issue
- Labels: `frontend`, `backend`, `database`, `auth`, `devops`, `testing`, `documentation`

### From open to closed

| Step | Status            | What happens                                                          |
|------|-------------------|-----------------------------------------------------------------------|
| 1    | **Open**          | Issue is created with description, acceptance criteria and labels    |
| 2    | **Assigned**      | A team member assigns themselves; prerequisites must be closed        |
| 3    | **In progress**   | The branch from the issue is created and work starts                  |
| 4    | **In review**     | A PR with `Closes #<issue>` is opened and a review requested          |
| 5    | **Closed**        | After approval and merge, GitHub closes the issue automatically       |

While working, tick off the acceptance criteria checkboxes in the issue.
If the work is not possible as described, write a comment in the issue instead of changing the scope silently.

### Daily progress screenshot

To make our progress visible, a screenshot of the GitHub issue list is committed **every working day**.

- Folder: `docs/progress/`
- File name: `YYYY-MM-DD.png`, e.g. `docs/progress/2026-12-18.png`
- Content: the issue list with open **and** closed issues (filter `is:issue`), so assignees and status are visible
- Commit message: `docs: add progress screenshot YYYY-MM-DD`
- Like every change, the screenshot is added through a branch and a pull request.
