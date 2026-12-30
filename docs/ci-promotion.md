# CI and release promotion

Code moves `feature -> Release-X.X.X -> main`. A merge into a release branch
publishes nothing. A release happens only when someone runs the **CD** workflow.

| Workflow | Runs when | Does |
| --- | --- | --- |
| `CI.yml` | A PR into `main` or `Release-*` is opened, changed or closed | Validates the plugin. After a merge into `Release-*`, closes the issues in the PR title and deletes the feature branch. |
| `CD.yml` | Run by hand | Merges `Release-X.X.X` into `main`, tags `vX.X.X` and publishes your release notes. |

Both write to the repository as our GitHub App, from the `JAVA_PLUGIN_APP_ID`
variable and the `JAVA_PLUGIN_APP_PRIVATE_KEY` secret.

## Feature branches

Start from the current release branch and open the PR into it, with the issue
number in the title. CI fails a title without one.

```bash
gh pr create --base Release-X.X.X --title "#12 Add a thing"
```

After the merge, CI closes the issues numbered in the PR title and deletes the
feature branch.

## Releasing

1. Set `version` in `.claude-plugin/plugin.json` to `X.X.X` on the release
   branch.
2. Write the notes in a Markdown file.
3. Run:

```bash
gh workflow run CD.yml -f version=X.X.X -F notes=@notes.md
```

The run stops before changing `main` if the merge conflicts, the version differs
from `plugin.json` or the plugin does not validate. To change the notes of a
published release, use `gh release edit`.

Use `gh` rather than the Actions tab, whose form drops the line breaks in notes.

## Limits

- GitHub only offers `CD.yml` once it is on `main`. Until then, merge the release
  branch into `main` by hand, which publishes nothing.
- A release that changes workflow files needs the app to have the Workflows
  permission.
