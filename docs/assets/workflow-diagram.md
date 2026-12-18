# Workflow Diagrams

Back to the [Team Workflow](../team-workflow.md).

## Issue → Branch → Pull Request → Merge

```mermaid
flowchart TD
    A[Issue created<br/>description, acceptance criteria, labels] --> B{Prerequisites<br/>closed?}
    B -- no --> W[Wait / work on prerequisite first] --> B
    B -- yes --> C[Team member assigns themselves]
    C --> D[Create branch from main<br/>prefix/short-name]
    D --> E[Commit small steps<br/>type scope: description #issue]
    E --> F[Push and open PR into main<br/>with 'Closes #issue']
    F --> P{CI pipeline<br/>green?}
    P -- no --> E
    P -- yes --> G[Review by another project member]
    G --> H{Approved?}
    H -- changes requested --> E
    H -- yes --> I[Merge commit into main]
    I --> J[Branch deleted]
    I --> K[Issue closed automatically]
```

## Branching Strategy

```mermaid
gitGraph
    commit id: "initial commit"
    branch docs/team-workflow
    checkout docs/team-workflow
    commit id: "docs: add workflow (#3)"
    checkout main
    merge docs/team-workflow
    branch feature/person-api
    checkout feature/person-api
    commit id: "feat(backend): add entity (#9)"
    commit id: "feat(backend): add controller (#9)"
    checkout main
    branch fix/grade-rounding
    checkout fix/grade-rounding
    commit id: "fix(backend): round grade (#14)"
    checkout main
    merge fix/grade-rounding
    merge feature/person-api
```

No commit is pushed directly to `main`. Every change arrives through a reviewed pull request
with a green pipeline and is merged with a merge commit.
