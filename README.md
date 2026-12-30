# java-coding-harness

A coding-agent plugin for Java development, with skills, hooks, and conventions
for writing, testing, and reviewing Java code. It is a skeleton so far: the
plugin manifest and two placeholder skills are in place, and there are no hooks
or Java conventions yet.

## Quick start

You need [Claude Code](https://code.claude.com/docs/en/overview). Load the
plugin from your clone for one session:

```bash
git clone https://github.com/ecillie/java-coding-harness.git
claude --plugin-dir ./java-coding-harness
```

The skills appear as `java-coding-harness:java-coding-harness` and
`java-coding-harness:example`.

## Run the checks

From the repository root:

```bash
claude plugin validate .
```

## Branches and releases

Code moves `feature -> Release-X.X.X -> main`. Open feature PRs into the release
branch. After a merge there, CI closes the linked issues and deletes the feature
branch.

To ship, write the release notes and run:

```bash
gh workflow run CD.yml -f version=X.X.X -F notes=@notes.md
```

It merges `Release-X.X.X` into `main`, tags `vX.X.X` and publishes the release.
Running it again for a published version only replaces the notes.

## Add a skill

Create `skills/<name>/SKILL.md` with a `name` and a `description` in its
frontmatter. The description is what Claude matches a request against, so say
when to use the skill and include phrases a user might type.

## Repository map

| Location | Purpose |
| --- | --- |
| `.claude-plugin/plugin.json` | Plugin name, version and author |
| `SKILL.md` | Top-level plugin skill, still a placeholder |
| `skills/example/SKILL.md` | Example skill to copy for new ones |
| `.github/workflows/` | CI and release automation |
