# .github

Shared configuration for my repositories.

## Renovate

`default.json` is the Renovate preset my repositories extend:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>sahidvelji/.github"]
}
```

It pins GitHub Actions to digests,
waits three days after a release before proposing it,
and automerges everything except major updates.
A repository adds its own settings after the `extends`;
its `packageRules` apply after the preset's, so they win.

`renovate-config.json` is what Renovate looks for
when it onboards a new repository:
the onboarding pull request extends it,
so new repositories pick up `default.json` without copying it.

Repositories follow the default branch,
so a change here reaches all of them on their next Renovate run.
A broken preset makes Renovate open a configuration-error issue
in every repository that extends it.
`renovate-config-validator` can catch that before pushing,
but it is optional.

## Repository settings

`repo-settings/` holds the GitHub settings my public repositories share,
and `mise run repo-settings` applies them:

- `settings.json`: merge options, features, secret scanning,
  and the default `GITHUB_TOKEN` permissions.
  Dependabot stays off, since Renovate proposes updates.
- `ruleset.json`: the `main` ruleset,
  which blocks deleting or force-pushing the default branch
  and asks for a pull request, with no approvals needed.
  Admins can bypass it.
- `repos.json`: the repositories to manage,
  each with the checks it requires.

Every run sends the full settings,
so running it again changes nothing
and running it fixes a repository that drifted.
Name repositories to apply only those,
and pass `--dry-run` to print the requests instead of sending them.
It needs a `gh` login with admin rights.
Add a new repository to `repos.json`, then run the task for it.

## Community health files

GitHub uses community health files in this repository,
such as `CONTRIBUTING.md`, `SECURITY.md` and issue templates,
as defaults for every repository that has none of its own.
Add them here only when they suit all of my repositories.

## Shared hk and mise config

`shared/` holds the lint setup every repository starts from:

- `hk.pkl`: the hk steps and the commit-message hook
- `mise.toml`: the tools those steps run
- `tasks.toml`: `mise run lint` and `mise run fix`

A repository loads all three at a release tag
and adds its own steps, tools and tasks:

```pkl
// hk.pkl
amends "hk:/git/github.com/sahidvelji/.github@v1.0.0/shared/hk.pkl"

import "hk:/Builtins.pkl"

steps {
  ["shellcheck"] = Builtins.shellcheck
}
```

```toml
# mise.toml
include = ["git::https://github.com/sahidvelji/.github.git//shared/mise.toml?ref=v1.0.0"]

[tools]
shellcheck = "0.12.0"

[settings]
lockfile_platforms = ["linux-x64", "macos-arm64"]

[task_config]
includes = [
  "mise-tasks",
  "git::https://github.com/sahidvelji/.github.git//shared/tasks.toml?ref=v1.0.0",
]
```

`task_config.includes` replaces the default task directories,
so a repository lists its own, such as `mise-tasks`, alongside the shared file.
A repository's own entries override the shared ones.
An included mise file cannot carry `[settings]` or `[tasks]`,
so each repository keeps its own `lockfile_platforms`.

hk accepts only a tag or a full commit SHA,
and hk and mise cache what they fetch,
so a change here reaches a repository once a new tag is published.
Tag `main` after merging a change to `shared/`;
the Renovate preset then opens a pull request in each repository
that bumps all three pins together.
This repository loads `shared/` by path, so it tracks every commit.

## Linting

`hk.pkl` runs the shared steps plus the shell checks this repository needs,
with tools from `mise.toml` and `shared/mise.toml`:
`mise run lint` checks everything and `mise run fix` applies fixes.
CI runs the same check on every pull request and push to `main`.
