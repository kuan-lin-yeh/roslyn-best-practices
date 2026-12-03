# Roslyn Best Practices

Cross-project objective best practices for authoring Roslyn `IIncrementalGenerator` pipelines.

## Contents

- [`roslyn-best-practices.md`](roslyn-best-practices.md) — Stage boundaries, equatable models, diagnostics-branch separation, and `CancellationToken` forwarding.

## Usage via `git subtree`

Add to a repository:

```bash
git subtree add --prefix=docs/best-practices/roslyn https://github.com/kuan-lin-yeh/roslyn-best-practices.git main --squash
```

Pull updates:

```bash
git subtree pull --prefix=docs/best-practices/roslyn https://github.com/kuan-lin-yeh/roslyn-best-practices.git main --squash
```

> Note: Merge PRs containing `git subtree add` / `pull` using **Create a merge commit** so Git preserves the `git-subtree-*` trailers for future pulls.
