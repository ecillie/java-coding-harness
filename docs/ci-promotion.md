# CI and release promotion

Code moves `feature -> Release-X.X.X -> main`. A merge into a release branch
publishes nothing. A release happens only when someone runs the **CD** workflow.

| Workflow | Runs when | Does |
| --- | --- | --- |
| `CI.yml` | A PR into or a push to `main` or `Release-*` | Validates the plugin. After a push to `Release-*`, also closes linked issues and deletes merged feature branches. |
| `CD.yml` | Run by hand from `main` | Merges `Release-X.X.X` into `main`, tags `vX.X.X` and publishes your release notes. |

## Feature branches

Start from the current release branch and open the PR into it, with the issue
number in the title. CI fails a title without one.

```bash
gh pr create --base Release-X.X.X --title "#12 Add a thing"
```

After the merge, CI closes the open issues numbered in the PR title, those that
the commits or the PR name with `Closes #N`, `Fixes #N` or `Resolves #N`, and
those linked in the PR's Development sidebar. It then deletes the feature branch, unless the branch has
commits the PR did not merge.

## Releasing

1. Set `version` in `.claude-plugin/plugin.json` to `X.X.X` on the release
   branch.
2. Write the notes in a Markdown file.
3. Run:

```bash
gh workflow run CD.yml -f version=X.X.X -F notes=@notes.md
```

The run stops before changing `main` if the merge conflicts, the version differs
from `plugin.json` or the plugin does not validate. Running it again for a
published version only replaces the notes.

Use `gh` rather than the Actions tab, whose form drops the line breaks in notes.

## Limits

- GitHub only offers `CD.yml` once it is on `main`. Until then, merge the release
  branch into `main` by hand, which publishes nothing.
- GitHub can refuse a push from the built-in token that includes workflow file
  changes. If CD fails for that reason, it needs a GitHub App token.
